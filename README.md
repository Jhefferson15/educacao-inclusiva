# Educação Inclusiva — Como Estrelas na Terra

![HTML5](https://img.shields.io/badge/HTML5-000000?style=flat-square&logo=html5&logoColor=38bdf8)
![CSS3](https://img.shields.io/badge/CSS3-000000?style=flat-square&logo=css3&logoColor=38bdf8)
![JavaScript](https://img.shields.io/badge/JavaScript-000000?style=flat-square&logo=javascript&logoColor=38bdf8)

Curta interativo para navegador, inspirado em *Como Estrelas na Terra*, sobre educação inclusiva. A história é apresentada em cenas animadas, com narração, diálogos e interações construídas com HTML, CSS e JavaScript.

## Recursos

- Navegação entre cenas, com indicadores de progresso e contador.
- Modo filme, para reprodução contínua da apresentação.
- Narração em texto, com opção de exibir ou ocultar.
- Controles de música e voz, incluindo seleção de voz quando disponível no navegador.
- Cenas animadas com personagens, cenários e efeitos visuais em CSS e JavaScript.
- Interações específicas por cena, organizadas em módulos separados.

## Tecnologias

- HTML5
- CSS3, com folhas de estilo separadas por responsabilidade
- JavaScript, sem framework
- Google Fonts e Material Symbols, carregados por CDN
- Scripts auxiliares em Python para geração de vozes

## Como executar

Não há etapa de build nem dependências para instalar. Clone o repositório e abra o arquivo `index.html` em um navegador moderno:

```bash
git clone https://github.com/Jhefferson15/educacao-inclusiva.git
cd educacao-inclusiva
```

Em seguida, abra `index.html`. Como as fontes e os ícones são carregados por CDN, a apresentação completa requer conexão com a internet.

## Estrutura do projeto

```text
.
├── index.html                                      # Página principal
├── Educacao_Inclusiva_Como_Estrelas_Na_Terra.html  # Versão alternativa da página
├── css/                                            # Base, layout, cenários, controles e animações
├── js/
│   ├── app.js                                      # Renderização e navegação entre cenas
│   ├── state.js                                    # Estado da apresentação
│   ├── data/                                       # Cenas e diálogos
│   ├── components/                                 # Personagens e cenários
│   ├── systems/                                    # Áudio, voz, efeitos e coreografia
│   └── interactions/                               # Interações de cada cena
├── scripts/                                        # Scripts de geração de vozes
└── test.html                                       # Página de testes
```

## Status

Projeto estático, sem processo de build. Não há licença definida no repositório.
