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

## Jogadores, moedas e ranking

- Cada jogador entra com nome e um código de 4 letras/números (confirmação). Neste aparelho o jogo lembra quem entrou.
- Tarefas dão moedinhas: lixo 5, varrida 10, regar 15. Com saldo, o botão "Desbloquear" libera Tunéli (450), Seu Pinhaldo (650), Dona Pinhália (750) e Fabinho (800); o preço sai do saldo.
- O ranking online usa o banco de dados da plataforma onde o jogo roda (Claude). Fora dela, o jogo usa só o ranking guardado no aparelho.
- Existe um login master (sem moedas, sem salvar, tudo liberado); a senha não fica no código, só um resumo dela.
