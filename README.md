# OSCAR ANTI-LACRAÇÃO — Plataforma de votação

Protótipo de plataforma de votação para o canal **Linhagem Geek** (Irmãos Alba).
O público (Esquadrão Nerdola) vota nos vencedores por categoria, no estilo Oscar,
com resultados revelados ao vivo.

## Como rodar

É um site estático, roda sem instalar nada:

```bash
cd oscar-anti-lacracao
python3 -m http.server 4599
# abrir http://localhost:4599
```

Ou simplesmente abrir o `index.html` direto no navegador.

## Estrutura

```
oscar-anti-lacracao/
├── index.html     # plataforma completa (HTML + CSS + JS num arquivo só)
├── assets/        # logo do canal, pôsteres e imagens reais
└── .claude/       # config de preview local
```

## O que já tem (Fase 1 — vitrine)

- Identidade visual do prêmio (dourado/cinematográfico)
- Votação por categorias estilo Oscar (Melhor Filme, Ator, Atriz, Vilão, Cena do Ano, Troféu Lacração)
- Resultado animado ao revelar o voto
- Placar "parcial ao vivo" com o líder de cada categoria, atualizando em tempo real
- Contador global de votos ao vivo

## Como editar os indicados

Tudo fica no array `CATS`, no fim do `index.html`. Cada categoria tem
`title`, um emoji `em` e a lista de `nominees` (título, filme/`e`, gênero/`g` e cor de fundo `bg`).

## Próximos passos (quando o projeto virar produto real)

- Login + voto único / anti-fraude
- Backend escalável para picos de tráfego (500k+ inscritos)
- Painel administrativo para abrir/fechar votações e ver resultados
- Overlay de resultados para usar durante a live
- Logo e pôsteres reais no lugar dos placeholders

---
Desenvolvido por **Evolvi**.
