# EndoBase

**Protótipo de apoio à decisão clínica em endocrinologia.** É uma ficha estruturada com análise automática de pertinência, abas por especialidade e catálogo de medicamentos com dados oficiais da ANVISA, CMED e RENAME embutidos. Também gera minuta, pedido de exames e receituário. Tudo funciona num único arquivo HTML, sem servidor e sem internet.

> ⚠️ **Aviso importante.** O EndoBase é um protótipo didático. **Não é prescrição, não substitui o julgamento clínico e não foi validado clinicamente.** As regras de análise precisam de revisão e assinatura de endocrinologista antes de qualquer uso assistencial. Não insira dados identificáveis de pacientes reais fora de um ambiente homologado (LGPD).

---

## Sumário

1. [Como abrir](#como-abrir)
2. [O que o EndoBase faz](#o-que-o-endobase-faz)
3. [Abas](#abas)
4. [Análise de pertinência (regras)](#análise-de-pertinência-regras)
5. [Dados oficiais embutidos](#dados-oficiais-embutidos)
6. [Como atualizar os dados](#como-atualizar-os-dados)
7. [Testes e qualidade](#testes-e-qualidade)
8. [EndoBot — robô de testes](#endobot--robô-de-testes)
9. [Estrutura do projeto](#estrutura-do-projeto)
10. [Privacidade e segurança](#privacidade-e-segurança)
11. [Limitações conhecidas](#limitações-conhecidas)
12. [Próximos passos](#próximos-passos)
13. [Histórico de versões](#histórico-de-versões)

---

## Como abrir

1. Baixe o arquivo `EndoBase_v6.1.html`.
2. Abra com **clique duplo**, ou arraste o arquivo para uma janela do **Chrome, Edge, Firefox ou Safari**.
3. Não é preciso instalar nada nem preencher dados antes: as abas funcionam logo ao abrir.

**As abas não respondem?** Você está numa pré-visualização que bloqueia scripts (visualizador de e-mail, Drive ou chat). Uma faixa vermelha no topo avisa isso. Baixe o arquivo e abra direto no navegador. No celular, abra pelo navegador e não pelo visualizador do app.

---

## O que o EndoBase faz

- **Ficha clínica estruturada:** identificação, hipóteses, saúde mental, medicamentos, exames, objetivos e opção farmacológica considerada.
- **Análise automática de pertinência:** 115 regras didáticas, cada uma com área e referência, geram achados em quatro níveis (urgente, alerta, info, ok).
- **Alertas ao vivo** enquanto se preenche. Em telas pequenas aparecem num botão flutuante.
- **Abas por especialidade** com campos próprios e cálculos automáticos (TFG CKD-EPI 2021, LDL de Friedewald, cálcio corrigido).
- **Catálogo de 93 princípios ativos**, com código ATC, controle especial (Portaria 344/98), registro ANVISA, preço CMED e presença na RENAME.
- **Interações medicamentosas:** lista curada com 25 interações relevantes em endocrinologia.
- **Documentos:** minuta de avaliação e plano, pedido de exames e receituário (comum e de controle especial em 2 vias).
- **Pacientes e evolução:** consultas salvas no navegador e gráficos de evolução de TSH, HbA1c, peso, TFG etc.
- **Calculadoras:** TFG, cálcio corrigido, LDL, HOMA-IR, IMC, conversão de unidades, STOP-BANG, GAD-7 e link para o FRAX.
- **Bateria com 275 casos clínicos fictícios**, executável pela própria página.

---

## Abas

| Aba | Conteúdo |
|---|---|
| **Pacientes e evolução** | Salvar consultas por código ou pseudônimo, reabrir, gráficos de evolução, exportar e importar backup (.json) |
| **Ficha geral** | Identificação, hipóteses clínicas, saúde mental (PHQ-9), medicamentos, antecedentes, exames em texto livre, objetivos, opção farmacológica |
| **Diabetes e metabolismo** | Tipo de DM, HbA1c, glicemia, creatinina (→ TFG), potássio, albuminúria, lipídios, hipoglicemia grave, DCV/IC/DRC, pancreatite, CMT/NEM2 |
| **Tireoide** | TSH, T4L, TRAb, anti-TPO, ACR TI-RADS e tamanho do nódulo, gestação |
| **Osso e cálcio** | T-score, fratura por fragilidade, cálcio e albumina (→ cálcio corrigido), PTH, vitamina D, tempo de bisfosfonato |
| **Gonadal e menopausa** | Duas dosagens de testosterona, LH, FSH, estradiol, prolactina, PSA, hematócrito, Ferriman-Gallwey, sangramento pós-menopausa |
| **Adrenal e hipófise** | Cortisol 8h, ACTH, supressão com dexametasona, sódio, incidentaloma (tamanho e densidade) |
| **Pedido de exames** | Painéis sugeridos pelas hipóteses assinaladas, editáveis, com CID-10 sugerido para conferência, e impressão |
| **Receituário** | Itens digitados pelo médico (o sistema **não sugere dose**), aviso de controle especial, checagem de interações, impressão |
| **Calculadoras** | TFG, cálcio corrigido, LDL, HOMA-IR, IMC, conversões, STOP-BANG, GAD-7, FRAX (link) |
| **Catálogo e dados oficiais** | Catálogo filtrável, busca de registros na ANVISA e importação de bases atualizadas |
| **Análise e minuta** | Achados da análise e minuta completa: gerar, copiar, baixar .txt, imprimir/PDF |
| **Testes** | Executa os 275 casos fictícios e mostra o resultado por categoria |
| **Fontes e regras** | Links oficiais, origem dos dados embutidos e tabela das 115 regras com referência e status de revisão |

A lateral tem também um seletor de **perfis fictícios**, que preenche a ficha com qualquer um dos 275 casos de teste.

---

## Análise de pertinência (regras)

As regras cobrem, entre outros:

- **Qualidade de dados:** valores implausíveis (altura em metros, PHQ-9 > 27, PA em cmHg), dados faltantes, paciente pediátrico.
- **Populações especiais:** idosos (idade isolada não justifica hormônio; TSH esperado para a idade), atletas (bradicardia fisiológica × sintomática; RED-S), fisiculturistas (IMC superestima adiposidade), usuários de anabolizantes (avaliação de risco, bloqueio de "ciclo/TPC"), pessoas trans e não binárias.
- **Diabetes e metabolismo:** pré-diabetes × diabetes, diagnóstico já conhecido, hiperglicemia acentuada, metformina e iSGLT2 conforme a TFG, aGLP-1 com CMT ou pancreatite, DM1 sem insulina, benefício cardiorrenal, LDL ≥ 190, TG ≥ 500.
- **Tireoide:** suprimido, subclínico, franco, idoso, levotiroxina sem indicação, critérios de PAAF (TI-RADS), metimazol no 1º trimestre.
- **Osso:** osteoporose densitométrica e clínica, hipercalcemia e hipocalcemia, bisfosfonato e TFG, descontinuação de denosumabe.
- **Gonadal e menopausa:** confirmação de hipogonadismo, primário × secundário, PSA, hematócrito, fertilidade, contraindicações ao estrogênio, proteção endometrial, IOP, menopausa precoce.
- **Adrenal e hipófise:** insuficiência adrenal, interferência de glicocorticoide, cortisol autônomo, incidentaloma, sódio, desmopressina.
- **Segurança geral:** risco de suicídio (PHQ-9 item 9), sintomas cardiovasculares, hipercalemia, perda de peso involuntária, medicamentos de risco na gestação, interações.
- **Regulatório:** controle especial, ausência de registro ativo na ANVISA, disponibilidade no SUS (RENAME).

Cada regra tem código, área, referência de origem e status **"revisão pendente por endocrinologista"**, consultáveis na aba *Fontes e regras*. Versão atual: **Regras v2.0**.

---

## Dados oficiais embutidos

Resumo gerado em **19/12/2026** a partir dos arquivos oficiais:

| Conjunto | Arquivo / documento | Uso |
|---|---|---|
| Registros de medicamentos | `DADOS_ABERTOS_MEDICAMENTOS.csv`, ANVISA (230.408 linhas) | Registros ativos e inativos, genéricos, empresas e nomes comerciais por princípio ativo |
| Preços | `TA_PRECO_MEDICAMENTO_GOV.csv`, CMED/ANVISA | Apresentações, PF 18%, PMVG 18%, tarja, uso hospitalar, comercialização em 2025 |
| Restrições | `TA_RESTRICAO_MEDICAMENTO.csv`, ANVISA | Restrição de prescrição (retenção de receita etc.) |
| SUS | RENAME 2024, Portaria GM/MS nº 6.324/2024 | Componente básico, estratégico ou especializado |
| Controle especial | Portaria SVS/MS 344/98, versão vigente RDC nº 1.036/2026 | Listas C1, C5 e B2 |

Achados relevantes dos dados: liotironina, bromocriptina, oxandrolona, gestrinona e DHEA estão **sem registro ativo**. A bromocriptina consta na RENAME mesmo assim.

> O **preço fábrica (PF) não é o preço ao consumidor (PMC)**, que não consta nesses arquivos.

---

## Como atualizar os dados

1. Baixe os arquivos em <https://dados.anvisa.gov.br/dados/>:
   - `DADOS_ABERTOS_MEDICAMENTOS.csv`
   - `TA_PRECO_MEDICAMENTO_GOV.csv` (ou `TA_PRECOS_MEDICAMENTOS.csv`)
2. No EndoBase, abra **Catálogo e dados oficiais → Importar dados oficiais** e selecione os arquivos.
3. A importação leva poucos segundos e substitui a base embutida. **Apagar dados importados** volta à base embutida.

As colunas são detectadas automaticamente. Se o formato mudar, um painel permite indicar a coluna certa.

---

## Testes e qualidade

| Nível | O que verifica | Resultado atual |
|---|---|---|
| **Casos clínicos fixos** | 275 perfis fictícios, cada um com os achados esperados e os proibidos | 275/275 |
| **Teste em massa** | 3.000 pacientes sintéticos aleatórios, com valores nos pontos de corte, comparados a um cálculo independente (TFG, glicemia, TSH, IMC), além da busca por lacunas de risco | 0 exceções, 0 contradições |
| **Ida e volta pela tela** | 700 pacientes preenchidos no formulário real, comparando tela e motor | 0 divergências |
| **EndoBot** | 850 verificações de interface em 6 tamanhos de tela | 0 erros, 0 avisos |

Problemas reais encontrados e corrigidos por esses testes: campos numéricos que apagavam valores com vírgula, síncope e dor torácica sem alerta com pulso normal, hipercalemia sem espironolactona, IECA/BRA/lítio na gestação, layout cortado no celular, entre outros (ver histórico).

---

## EndoBot — robô de testes

Script em Python que abre o EndoBase em desktop, notebook, tablet e celular (em pé, deitado e Android pequeno) e testa tudo:

- todas as abas;
- todas as opções de listas e caixas de seleção;
- campos numéricos com vírgula, ponto e texto inválido;
- todos os botões;
- downloads, impressão e importações;
- layout responsivo, áreas de toque, rótulos e erros de JavaScript.

```bash
pip install playwright
python -m playwright install chromium
python endobot.py EndoBase_v6.1.html
```

Opções úteis:

```bash
python endobot.py EndoBase_v6.1.html --telas celular,desktop   # só algumas telas
python endobot.py EndoBase_v6.1.html --rapido                   # sem varrer todas as opções
python endobot.py EndoBase_v6.1.html --saida meu_relatorio      # pasta do relatório
```

O relatório fica em `relatorio_endobot/relatorio.html`, com resumo por tela, lista de problemas e capturas de cada aba. O script termina com código 1 se houver erro, o que permite usá-lo em integração contínua.

---

## Estrutura do projeto

| Arquivo | Descrição |
|---|---|
| `EndoBase_v6.1.html` | Aplicação completa: interface, regras, catálogo, dados embutidos e testes (cerca de 1,4 MB) |
| `endobot.py` | Robô de testes de interface |
| `Relatorio EndoBot.html` | Último relatório do robô |
| `README.md` | Este documento |

Organização interna do script dentro do HTML, na ordem:

| Módulo | Conteúdo |
|---|---|
| `clinical_extra` | Interações curadas e painéis de exames |
| `catalog` | 93 princípios ativos: área, ATC, classe, nota de segurança, controle e termos de busca |
| `rules` | Governança das regras: área, referência e status de revisão |
| `schema` | Campos das abas especializadas |
| `snapshot` | Dados oficiais embutidos e índice de registros ativos |
| `core` | Motor de análise (`analyze`), cálculos (`egfr`, `correctedCa`, `friedewald`) e minuta (`buildMinuta`) |
| `tests` | 275 casos clínicos fictícios (`TESTS`, `runTests`) |
| `ui`, `ui2` | Interface: abas, alertas ao vivo, importadores, calculadoras, pacientes, exames, receituário |

O motor de análise é **independente da interface** (`analyze(dados)` → achados), o que facilita levar as regras para um backend no futuro.

---

## Privacidade e segurança

- Nenhum dado é enviado para servidor. Tudo roda no navegador.
- Os pacientes ficam no **armazenamento local do navegador**. Use **código ou pseudônimo**, nunca nome completo, CPF ou contato. Faça backup pela exportação .json.
- Para uso assistencial real são necessários: servidor seguro, login e controle de acesso, trilha de auditoria, criptografia, conformidade com a **LGPD** (dados de saúde são sensíveis) e avaliação de enquadramento regulatório como **software médico (ANVISA, RDC 657/2022)**.
- Receitas impressas exigem assinatura. Receita digital válida exige assinatura **ICP-Brasil**, que não está implementada.

---

## Limitações conhecidas

- **Regras sem validação clínica:** pontos de corte e condutas precisam de revisão por endocrinologista.
- **Interações:** a lista é curada e didática. Para produção, é preciso uma base de interações licenciada.
- **Códigos ATC e listas de controle:** conferir no índice WHOCC e na atualização vigente da Portaria 344/98. O orlistate consta como incluído na lista C1 em 1999 e não se localizou a exclusão no histórico; conferir na lista consolidada.
- **Contagens do catálogo** são por princípio ativo e incluem associações.
- **Navegadores:** testado em Chrome/Chromium em vários tamanhos de tela; recomenda-se conferir no Safari de um iPhone real.
- **Excesso de alertas:** cerca de 6% dos pacientes sintéticos com múltiplos problemas recebem 9 alertas ou mais. Agrupar por área e destacar os 3 mais graves é a próxima melhoria.

---

## Próximos passos

1. Revisão clínica das 115 regras por um painel de endocrinologistas, com assinatura e data por regra.
2. Testes com casos reais anonimizados, comparando os alertas do EndoBase com a conduta adotada.
3. Agrupamento e priorização dos alertas.
4. Base de interações licenciada e ajuste de dose renal.
5. Versão com servidor (login, auditoria, LGPD) e integração com prontuários (FHIR).
6. Atualização periódica automática dos dados oficiais.

---

## Histórico de versões

| Versão | Principais mudanças |
|---|---|
| **v1** (protótipo) | Ficha estruturada e gerador de minuta |
| **v1.1** | Análise de pertinência, 178 casos de teste; correção da minuta com `\n` literal |
| **v2** | Abas por especialidade, TFG automática, catálogo de 90 ativos com ATC e controle, importadores ANVISA/CMED, calculadoras, tabela de regras com fontes, 238 testes |
| **v3** | Pacientes e evolução, pedido de exames, receituário, interações medicamentosas, bulário, 250 testes |
| **v4** | Dados oficiais embutidos (ANVISA, CMED, restrições, RENAME 2024); somapacitana, somatrogona e DHEA (C5); 258 testes |
| **v5** | Teste em massa com 3.700 pacientes: campos aceitam vírgula; novos alertas (sintoma cardiovascular, hipercalemia, hiperglicemia acentuada, perda de peso involuntária, IECA/BRA/lítio na gestação); diabetes já conhecido; 275 testes |
| **v6** | EndoBot: layout responsivo corrigido no celular e tablet, abas em linha deslizante, botão flutuante de alertas, rótulos de acessibilidade |
| **v6.1** | Aviso automático quando o arquivo é aberto num visualizador que bloqueia scripts |

---

*EndoBase: protótipo demonstrativo para discussão clínica e desenvolvimento. Dados de pacientes nos testes são fictícios.*
