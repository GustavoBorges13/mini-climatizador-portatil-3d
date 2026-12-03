> [!IMPORTANT]
> Alunos: Alfredo Ribeiro; Gustavo Silva; Pedro Henrique 

# Mini Climatizador Portátil em Impressão 3D

Protótipo funcional de um mini climatizador de bancada baseado em troca térmica indireta com garrafa congelada e controle eletrônico de velocidade via PWM 12 V. O projeto foi modelado manualmente sob medida no **Onshape** e fabricado por manufatura aditiva (FDM) em filamento **PLA** como parte do Projeto Integrador da disciplina de **Impressão 3D com Inteligência Artificial** na **Universidade Federal de Catalão (UFCAT)**.

| Protótipo Físico Montado (PLA Branco) | Montagem Digital Paramétrica (Onshape) |
| :---: | :---: |
| ![Protótipo Físico Montado](docs/imagens/prototipo_fisico.png) | ![Montagem Digital no Onshape](docs/imagens/visao_onshape_montagem.png) |

---

## Autores e Informações Acadêmicas

- **Equipe de Desenvolvimento:** Alfredo, Gustavo Borges e Pedro Henrique
- **Instituição:** Universidade Federal de Catalão (UFCAT), Catalão/GO
- **Disciplina:** Impressão 3D com Inteligência Artificial (Projeto Integrador, 2026)
- **Ferramentas Utilizadas:** Onshape (CAD 3D paramétrico), UltiMaker Cura / Creality Print (fatiamento para Creality Ender 3 Pro) e OpenSCAD (estudo conceitual inicial com IA)

### Documentos do Projeto

| Documento / Recurso | Formatos Disponíveis | Descrição |
| :--- | :---: | :--- |
| **Apresentação dos Slides** | [PDF](docs/apresentacao/Apresentacao_Mini_Climatizador_Final.pdf) \| [PPTX](docs/apresentacao/Apresentacao_Mini_Climatizador_Final.pptx) | Apresentação final do protótipo, comparativo de fatiamento, circuito e testes |
| **Relatório Técnico-Reflexivo** | [PDF](docs/relatorio/Relatorio_Mini_Climatizador_Preenchido.pdf) \| [DOCX](docs/relatorio/Relatorio_Mini_Climatizador_Preenchido.docx) | Relatório completo com metodologia, decisões de projeto, tabela de testes e avaliação do uso de IA |
| **Matriz de Brainstorming** | [Google Sheets](https://docs.google.com/spreadsheets/d/1DIBwyAPDV8PFd0fBQTq_8UiUw-T8gWbwPEC4XKY5kyk/edit?usp=sharing) | Planilha pública com levantamento de problemas reais e funil de decisão da equipe |
| **Montagem CAD Completa** | [STEP](modelos_3d/montagem_completa/montagem.step) \| [STL](modelos_3d/montagem_completa/montagem.stl) | Conjunto completo com 13 instâncias e 24 restrições de montagem exportado do Onshape |

---

## 1. Motivação, Problema e Funcionamento

Em dias quentes em Catalão/GO, estudar ou trabalhar por horas seguidas no computador torna-se desconfortável quando o ambiente não conta com ar-condicionado. Ventiladores comuns apenas movimentam o ar quente já presente na sala, enquanto climatizadores evaporativos improvisados com água aberta geram risco de vazamento e respingos próximos a notebooks, fontes e tomadas.

Para contornar esse problema com baixo custo e segurança elétrica, desenvolvemos um duto compacto que utiliza uma **garrafa plástica lacrada de aproximadamente 250 mL com água congelada** como núcleo térmico:

1. A ventoinha traseira de **80 mm (12 V DC)** capta o ar externo e o impulsiona para dentro do invólucro.
2. O fluxo de ar percorre o espaço anelar entre a parede interna cilíndrica do duto e a superfície gelada da garrafa, resfriando-se por troca térmica indireta sem contato direto com água líquida.
3. Toda a umidade condensada na parede externa da garrafa permanece retida dentro da câmara fechada em PLA, facilitando a troca rápida do refil congelado pela tampa frontal.
4. Na saída, o funil cônico interno da tampa concentra o escoamento e o direciona pelos **59 furos circulares** da grelha frontal, com vazão ajustável pelo potenciômetro do módulo PWM.

| Corte Lateral do Fluxo Interno | Vista Explodida dos Componentes |
| :---: | :---: |
| ![Corte Lateral com Garrafa](docs/imagens/corte_lateral_garrafa.png) | ![Vista Explodida da Montagem](docs/imagens/visao_explodida.png) |

---

## 2. Evolução do Projeto: IA no OpenSCAD vs. Modelagem Manual no Onshape

Na etapa inicial de concepção, utilizamos ferramentas de Inteligência Artificial generativa com código **OpenSCAD** (inspirados no conceito maker [*Cheap AC cooler - 3D printed*](https://www.instructables.com/Cheap-AC-cooler-3D-printed/)) para explorar formatos de duto. Na prática, o modelo gerado por IA mostrou-se inviável para fabricação real: ele dividia o climatizador em **12 partes separadas**, exigia mais de um rolo inteiro de filamento (**1.196,99 g de PLA**), levava mais de **33 horas** de impressão e usava medidas genéricas sem folgas reais para os nossos componentes físicos.

A equipe decidiu descartar a malha gerada por IA e **modelar 100% do projeto manualmente do zero no Onshape**, medindo cada componente real (garrafa, ventoinha de 80 mm, placa PWM e parafusos) para garantir encaixes precisos logo na primeira impressão.

| Indicador de Projeto e Fabricação | Versão Inicial (IA + OpenSCAD) | Versão Final (Onshape Manual) | Redução / Ganho Direto |
| :--- | :---: | :---: | :---: |
| **Quantidade de peças impressas** | 12 partes + suportes espirais | **6 peças** (1 invólucro, 1 tampa e 4 espaçadores) | **-50% de peças** |
| **Massa total de filamento PLA** | 1.196,99 g (1,20 kg) | **321,38 g** | **-875,61 g (-73,1%)** |
| **Tempo estimado de impressão** | 33 h 32 min | **21 h 38 min** | **-11 h 54 min (-35,5%)** |
| **Custo de material (PLA a R$ 80/kg)** | R$ 95,76 | **R$ 25,71** | **-R$ 70,05 por unidade** |
| **Precisão dimensional** | Medidas genéricas com risco de folga | **Cotas reais medidas em bancada** | Montagem direta sem retrabalho |

*Parâmetros padronizados de fatiamento na Creality Ender 3 Pro: bico de 0,4 mm, altura de camada de 0,20 mm, 3 perímetros de parede, 10% de preenchimento interno (infill) e impressão sem suportes.*

---

## 3. Catálogo de Peças Impressas em 3D

Todos os arquivos prontos para fatiamento e impressão estão organizados em [`modelos_3d/pecas_impressao/`](modelos_3d/pecas_impressao/). Abaixo estão os detalhes dimensionais, previews renderizados e posicionamento de mesa de cada peça.

---

### 3.1 Invólucro Principal (`Involucro.stl`)

- **Arquivo STL:** [`modelos_3d/pecas_impressao/Involucro.stl`](modelos_3d/pecas_impressao/Involucro.stl)
- **Quantidade:** 1 unidade
- **Dimensões externas:** `80,0 × 95,0 × 220,0 mm`
- **Tempo de impressão:** `18 h 34 min`
- **Consumo e custo:** `287,97 g` de PLA (`R$ 23,04`)
- **Função e orientação na mesa:** Corpo monolítico que integra a câmara cilíndrica interna para a garrafa congelada, o alojamento traseiro da ventoinha de 80 mm com furos piloto para fixação, o suporte externo para a placa PWM e a canaleta superior para passagem da fiação. Na impressora, a peça é posicionada **em pé e invertida em 180° (de cabeça para baixo)**, apoiando a face frontal da tampa diretamente na mesa aquecida para manter a caixa do PWM próxima à base e dispensar suportes.

| Preview 3D Renderizado | Fatiamento na Mesa (Invertido 180°) |
| :---: | :---: |
| ![Render 3D do Invólucro](docs/imagens/previews_pecas/involucro_render.png) | ![Fatiamento do Invólucro](docs/imagens/fatiamento_slicer/1_involucro_slicer.png) |

---

### 3.2 Tampa Frontal com Grelha e Funil Interno (`Tampa.stl`)

- **Arquivo STL:** [`modelos_3d/pecas_impressao/Tampa.stl`](modelos_3d/pecas_impressao/Tampa.stl)
- **Quantidade:** 1 unidade
- **Dimensões externas:** `80,0 × 80,0 × 19,0 mm`
- **Tempo de impressão:** `2 h 51 min`
- **Consumo e custo:** `31,17 g` de PLA (`R$ 2,49`)
- **Função e orientação na mesa:** Fechamento frontal removível por encaixe sob pressão para inserção e retirada rápida da garrafa congelada. Reúne em peça única a grelha com **59 furos circulares** de ventilação e um funil cônico interno que direciona o ar resfriado para fora. É impressa deitada com a face externa apoiada diretamente sobre a mesa, garantindo acabamento liso e ângulos internos autossustentados.

| Preview 3D Renderizado (Vista Externa e Interna) | Fatiamento na Mesa (Face Externa na Base) |
| :---: | :---: |
| ![Render 3D da Tampa](docs/imagens/previews_pecas/tampa_render.png) | ![Fatiamento da Tampa](docs/imagens/fatiamento_slicer/2_tampa_slicer.png) |

---

### 3.3 Suportes Cilíndricos de Reforço da Ventoinha (`suporte_ventoinha.stl`)

- **Arquivo STL:** [`modelos_3d/pecas_impressao/suporte_ventoinha.stl`](modelos_3d/pecas_impressao/suporte_ventoinha.stl)
- **Quantidade:** 4 unidades
- **Dimensões unitárias:** `Ø 7,4 × 16,0 mm` (cilindro vazado)
- **Tempo de impressão (4 un.):** `0 h 13 min`
- **Consumo e custo (4 un.):** `2,24 g` de PLA (`R$ 0,18`)
- **Função e orientação na mesa:** Espaçadores cilíndricos criados especificamente para preencher o vão aberto existente entre as duas abas de cada canto da ventoinha de 80 mm. Quando o parafuso atravessa o cooler para se fixar no invólucro, esse cilindro recebe a compressão do aperto e impede que as quinas plásticas da ventoinha trinquem ou enverguem. Podem ser impressos isoladamente em 13 minutos ou na mesma bandeja junto com a tampa ([ver bandeja combinada](docs/imagens/fatiamento_slicer/4_tampa_e_suportes_slicer.png)).

| Preview 3D Renderizado | Fatiamento na Mesa (Conjunto com 4 Unidades) |
| :---: | :---: |
| ![Render 3D do Suporte da Ventoinha](docs/imagens/previews_pecas/suporte_ventoinha_render.png) | ![Fatiamento dos 4 Suportes](docs/imagens/fatiamento_slicer/3_suportes_ventoinha_4x_slicer.png) |

---

### Resumo Consolidado de Impressão 3D

| Peça | Arquivo STL | Qtd. | Dimensões (mm) | Tempo | Filamento (g) | Custo Estimado |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Invólucro Principal** | [`Involucro.stl`](modelos_3d/pecas_impressao/Involucro.stl) | 1x | 80,0 × 95,0 × 220,0 | 18 h 34 min | 287,97 g | R$ 23,04 |
| **Tampa Frontal** | [`Tampa.stl`](modelos_3d/pecas_impressao/Tampa.stl) | 1x | 80,0 × 80,0 × 19,0 | 2 h 51 min | 31,17 g | R$ 2,49 |
| **Suportes da Ventoinha** | [`suporte_ventoinha.stl`](modelos_3d/pecas_impressao/suporte_ventoinha.stl) | 4x | Ø 7,4 × 16,0 | 0 h 13 min | 2,24 g | R$ 0,18 |
| **Total do Protótipo** | **3 modelos (6 peças)** | **6 un.** | **Conjunto completo** | **21 h 38 min** | **321,38 g** | **R$ 25,71** |

---

## 4. Componentes Comerciais de Referência e Montagem CAD

Para validar todas as folgas mecânicas, alinhamentos de furos e espaço interno antes de iniciar a impressão, os itens comerciais e o elemento refrigerante foram modelados ou importados como peças de referência em [`modelos_3d/componentes_referencia/`](modelos_3d/componentes_referencia/) e unidos na montagem final em [`modelos_3d/montagem_completa/`](modelos_3d/montagem_completa/).

| Garrafa Congelada (~250 mL) | Ventoinha Axial 80 mm (12 V DC) |
| :---: | :---: |
| ![Render 3D da Garrafa](docs/imagens/previews_pecas/garrafa_render.png) | ![Render 3D da Ventoinha 80mm](docs/imagens/previews_pecas/ventoinha_80mm_render.png) |
| **Arquivo:** [`Garrafa.stl`](modelos_3d/componentes_referencia/Garrafa.stl) (`Ø 65,0 × 196,7 mm`)<br>Núcleo térmico lacrado inserido na câmara interna para resfriar o ar sem risco de vazamento. | **Arquivo:** [`ventoinha_80mm.stl`](modelos_3d/componentes_referencia/ventoinha_80mm.stl) (`80,0 × 80,0 × 25,0 mm`)<br>Cooler brushless 12 V DC acoplado na traseira do invólucro para forçar o fluxo de ar pelo duto. |

| Controlador de Velocidade DC PWM | Parafuso Auto-atarraxante (4 unidades) |
| :---: | :---: |
| ![Render 3D do Módulo PWM](docs/imagens/previews_pecas/modulo_pwm_render.png) | ![Render 3D do Parafuso](docs/imagens/previews_pecas/parafuso_render.png) |
| **Arquivo:** [`dc_pwm_controller_board.stl`](modelos_3d/componentes_referencia/dc_pwm_controller_board.stl) (`49,5 × 31,0 × 17,8 mm`)<br>Placa controladora PWM encaixada no alojamento superior externo, permitindo regular a rotação pelo potenciômetro. | **Arquivo:** [`parafuso.stl`](modelos_3d/componentes_referencia/parafuso.stl) (`Ø 6,8 × 34,2 mm`)<br>Parafusos que atravessam as abas da ventoinha e os espaçadores cilíndricos, rosqueando diretamente no PLA. |

### Conjunto Completo Montado (`montagem.step` e `montagem.stl`)

| Render 3D da Malha Completa | Vista Dimétrica de Engenharia (CAD) |
| :---: | :---: |
| ![Render 3D da Montagem Completa](docs/imagens/previews_pecas/montagem_completa_render.png) | ![Vista Dimétrica da Montagem](docs/imagens/visao_dimetrica.png) |

- **Arquivos da montagem:** [`montagem.step`](modelos_3d/montagem_completa/montagem.step) (formato neutro editável em qualquer software CAD) e [`montagem.stl`](modelos_3d/montagem_completa/montagem.stl) (`97,3 × 96,9 × 251,3 mm`).

---

## 5. Circuito Elétrico 12 V DC com Controle PWM

O sistema elétrico opera inteiramente em baixa tensão contínua (**12 V DC**), dispensando microcontroladores e programação embarcada:

- **Entrada de alimentação (`Power +` / `Power -` ou `V+` / `V-`):** recebe os 12 V DC provenientes de uma fonte chaveada externa de bancada/parede, mantendo os circuitos internos isolados da rede elétrica residencial (127 V / 220 V AC).
- **Saída modulada (`Motor +` / `Motor -` ou `M+` / `M-`):** alimenta diretamente os fios positivo (vermelho) e negativo (preto) da ventoinha de 80 mm passando pela canaleta superior integrada ao invólucro, permitindo controle contínuo de velocidade e ruído pelo knob frontal.

![Diagrama Elétrico do Mini Climatizador](docs/imagens/diagrama_eletrico.png)

---

## 6. Montagem de Bancada, Testes Práticos e Escalabilidade

Durante a montagem física e os testes de funcionamento do protótipo, destacaram-se quatro resultados práticos importantes:

1. **Fixação auto-atarraxante da ventoinha com reforço nos cantos:** os furos traseiros do invólucro foram modelados com diâmetro ligeiramente menor que o da rosca dos parafusos comprados, permitindo que o próprio parafuso moldasse o filete no PLA e travasse com firmeza sem precisar usar cola quente. Os 4 cilindros de reforço (`suporte_ventoinha.stl`) cumpriram exatamente o papel de sustentar o vão entre as abas da ventoinha durante o aperto.
2. **Precisão das medidas e ajuste fino da tampa:** como todas as peças foram modeladas manualmente com base nas cotas reais, a montagem geral teve dificuldade mínima e encaixou de primeira. A única intervenção manual necessária ocorreu na tampa frontal, que foi impressa de última hora e ficou justa demais devido à expansão natural das paredes na impressão FDM; um lixamento rápido nas bordas externas resolveu o encaixe imediatamente (para impressões futuras, recomenda-se aplicar folga de `0,25 mm a 0,35 mm` diretamente no CAD).
3. **Desempenho térmico de curta distância:** como a ventoinha de 80 mm utilizada não possuía folha de dados informando sua rotação nominal (provavelmente de baixo RPM e limitada a 12 V), não foi possível calcular analiticamente a vazão. Em teste prático dentro de um ambiente fechado com a garrafa congelada instalada, o protótipo entrega uma brisa perceptivelmente fria para uso individual próximo, posicionado a cerca de **20 cm do rosto**.
4. **Escalabilidade direta para ventoinhas de 120 mm:** pelo fato de toda a geometria no Onshape ter sido construída de forma proporcional e milimetricamente amarrada, qualquer pessoa que deseje maior alcance de ventilação pode redimensionar o conjunto para o padrão comercial de **120 mm** praticamente sem precisar alterar a arquitetura das peças.

---

## 7. Estrutura de Pastas do Repositório

```text
mini-climatizador-portatil-3d/
├── README.md
├── docs/
│   ├── apresentacao/
│   │   ├── Apresentacao_Mini_Climatizador_Final.pdf
│   │   └── Apresentacao_Mini_Climatizador_Final.pptx
│   ├── relatorio/
│   │   ├── Relatorio_Mini_Climatizador_Preenchido.pdf
│   │   └── Relatorio_Mini_Climatizador_Preenchido.docx
│   └── imagens/
│       ├── prototipo_fisico.png
│       ├── visao_onshape_montagem.png
│       ├── visao_dimetrica.png
│       ├── visao_explodida.png
│       ├── corte_lateral_garrafa.png
│       ├── diagrama_eletrico.png
│       ├── previews_pecas/
│       │   ├── involucro_render.png
│       │   ├── tampa_render.png
│       │   ├── suporte_ventoinha_render.png
│       │   ├── garrafa_render.png
│       │   ├── ventoinha_80mm_render.png
│       │   ├── modulo_pwm_render.png
│       │   ├── parafuso_render.png
│       │   └── montagem_completa_render.png
│       └── fatiamento_slicer/
│           ├── 1_involucro_slicer.png
│           ├── 2_tampa_slicer.png
│           ├── 3_suportes_ventoinha_4x_slicer.png
│           └── 4_tampa_e_suportes_slicer.png
└── modelos_3d/
    ├── pecas_impressao/
    │   ├── Involucro.stl
    │   ├── Tampa.stl
    │   └── suporte_ventoinha.stl
    ├── componentes_referencia/
    │   ├── Garrafa.stl
    │   ├── ventoinha_80mm.stl
    │   ├── dc_pwm_controller_board.stl
    │   └── parafuso.stl
    └── montagem_completa/
        ├── montagem.step
        └── montagem.stl
```
