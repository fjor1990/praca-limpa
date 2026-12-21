# Praça Limpa

Jogo 3D de navegador (three.js) sobre cuidar da praça com a Família Pinha: varrer, recolher o lixo, regar e levar tudo ao ecoponto.

## Rodar no computador

O jogo precisa de um servidor local (abrir o `index.html` direto não funciona):

```
python -m http.server 8000
```

Depois abra http://localhost:8000.

## Publicar na web

No GitHub: **Settings > Pages > Deploy from a branch > main / (root)**.

## Músicas

- `musica-inicio.mp3`: toca em loop na tela inicial (começa no primeiro toque/clique, por regra dos navegadores).
- `musica-final.mp3`: refrão de "Gesto Simples" (0:45 a 1:03), em loop no final do jogo, com a família dançando.

## Jogadores, vitórias e ranking

- Cada jogador entra com apelido e um código de 4 letras/números. O código não é guardado em texto, só um resumo dele.
- Personagens são liberados por vitórias (partidas completas): Tunéli 2, Seu Pinhaldo 3, Dona Pinhália 4 e Fabinho 5.
- Tarefas dão pontos (lixo 5, varrida 10, regar 15) que contam para o ranking, mesmo saindo no meio da partida.
- O ranking online usa o banco de dados da plataforma onde o jogo roda (Claude). Fora dela, o jogo usa só o ranking guardado no aparelho. O ranking não é à prova de trapaça.
- Existe um login master (sem pontos, sem salvar, tudo liberado); a senha não fica no código, só um resumo dela.
