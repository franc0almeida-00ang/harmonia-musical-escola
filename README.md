# Harmonia Musical — Escola de Música

Site institucional em HTML, CSS e JavaScript puros (sem frameworks, sem build tools) para a Harmonia Musical, escola de música em Recife/PE especializada em piano, violão, canto e bateria.

## Estrutura

```
harmonia-musical-escola/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.md
```

## Como visualizar

Basta abrir `index.html` no navegador, ou servir a pasta com um servidor estático simples:

```
python3 -m http.server 8309
```

E acessar `http://localhost:8309`.

## Seções

- Header fixo com menu mobile (hamburger)
- Hero com imagem de fundo e chamadas para ação
- Contadores animados (alunos, anos, instrumentos, avaliação)
- Sobre a escola e diferenciais
- Cursos oferecidos (Piano, Violão, Canto, Bateria)
- Planos e preços
- Depoimentos de alunos
- Horário de funcionamento
- Contato (formulário demo + WhatsApp) e rodapé

## Tecnologias

- HTML5 semântico
- CSS3 (custom properties, grid, flexbox, animações)
- JavaScript vanilla (IntersectionObserver, requestAnimationFrame)
- Google Fonts: Lora + Nunito Sans

## Paleta de cores

- `--bg`: #faf6f0 (fundo claro e quente)
- `--bg-alt`: #f3ece0
- `--card`: #ffffff
- `--border`: #e8dcc8
- `--text`: #2c2418
- `--text-muted`: #7d7160
- `--accent`: #3d6b6b (verde-azulado)
- `--accent-2`: #c98a3e (dourado mostarda)
