# LeadScale Geodados

Dados públicos preparados para os estudos de viabilidade e geomarketing da LeadScale.
O IBGE e o OpenStreetMap não abrem a partir do ambiente do Claude, então as automações (GitHub Actions) baixam os arquivos oficiais e guardam aqui um resumo por estado.

Automações (aba Actions, botão "Run workflow", informar a sigla do estado):
- **1 - Catalogar arquivos do IBGE**: lista o que o IBGE publica e baixa os dicionários de variáveis.
- **2 - Processar estado (setores censitários)**: população por idade e sexo, tipo de moradia e renda por setor censitário; classe social e PEA por área de ponderação. Fonte: IBGE, Censo 2022.
- **3 - Camada de rua (OpenStreetMap)**: vias com classe e nome, cruzamentos, comércio e serviços, paradas de transporte e polos (shopping, supermercado, hospital). Fonte: © colaboradores do OpenStreetMap, licença ODbL. Rodar de novo a cada 3 a 6 meses para atualizar.

Estados processados: SP e BA (setores); SP (camada de rua).

## Duas perguntas, duas ferramentas

**1. A região sustenta a loja?** (quem mora perto)

```
python tools/perfil_raio.py SP <lat> <lon> <raio_km> --publico m:20-59
```

População, domicílios, faixa etária, público-alvo, casa x apartamento, renda do responsável, PEA estimada e classe social estimada (A++ a E) do raio.

**2. Qual é o melhor ponto dentro da região?** (onde a loja fica na malha da cidade)

```
python tools/perfil_ponto.py SP --ponto "Rua X, 100" <lat> <lon> --ponto "Av. Y, 200" <lat> <lon>                                 --ref "Unidade de referência" <lat> <lon>                                 [--via "Rua X, 100=7"] [--paradas "Unidade de referência=8"] [--google comercio.json]
```

Saída descritiva: via em frente e sua classe no OSM, avenida principal mais próxima, cruzamento a até 30 m do endereço, comércio a 100/200/400 m e na própria rua, paradas de ônibus a até 400 m e na própria rua, distância a shopping e supermercado.

**Tipo de via** (sugerido, sempre conferido à mão e corrigido com `--via`): avenida = 10; rua com linha de ônibus ou via coletora = 7; rua local com comércio contínuo = 5; rua local residencial = 3. O OSM marca como "residencial" muita rua de bairro com ônibus e comércio; parada de ônibus colada na própria rua é a prova de que passa linha ali.

**Esquina:** o script só informa o cruzamento mais próximo do endereço. Se a loja está na esquina depende da posição dela no imóvel (planta ou visita), por isso a esquina não entra em nota nenhuma.

**Nota do ponto (experimental, 0 a 10).** Ainda não validada com resultados reais de unidades: em estudos, mostrar o ponto como tabela descritiva, sem nota.

| Bloco | Peso | O que mede |
|---|---|---|
| Tipo de via | 25% | a escala acima |
| Comércio em volta | 35% | lojas e serviços a até 200 m e ao longo da rua do ponto (escala log, 40 lojas a 200 m = 10), contado uma vez só |
| Polos | 20% | shopping a até 500 m = 10, 1 km = 8, 1,5 km = 6; supermercado a até 200 m = 6 |
| Transporte | 20% | paradas de ônibus a até 400 m: nenhuma = 2, 1 = 5, 2 a 3 = 7, 4 ou mais = 10. Fora das capitais o OSM costuma não ter as paradas: contar no Google Maps e passar `--paradas` |

Mudanças de dez/2026: saiu o bônus de "rua comercial" (contava o comércio duas vezes), saiu o bônus de esquina (era medido pelo endereço, não pela loja), saíram visibilidade e volume de carros (não há dado público para ruas de bairro; ficam para a visita). Num teste com três unidades em operação, transporte e polos quase não diferenciaram os pontos, e a nota do ponto não acompanhou o resultado das lojas; a região explicou bem mais. Por isso a nota fica como experimental até haver mais unidades para calibrar.

**Comércio pelo Google Maps.** O OpenStreetMap tem poucas lojas cadastradas em parte do Brasil (o script avisa em `cobertura_osm`). Nesses casos, rodar buscas no Google Maps em volta do ponto, salvar os lugares num JSON e usar:

```
python tools/comercio_google.py <lat> <lon> "<nome do ponto>" "<rua do ponto>" lugares.json comercio.json
```

Depois passar `--google comercio.json` ao `perfil_ponto.py`. Cada busca do Google devolve no máximo 10 lugares, então a contagem é um piso; a soma de avaliações a até 200 m é um indicador indireto de movimento.

O que nenhuma base pública mede e precisa de olho humano: posição da loja no imóvel, fachada, letreiro, aparência da rua, estacionamento, volume de carros e pedestres.
