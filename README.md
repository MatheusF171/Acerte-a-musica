<h1 align="center">🎵 Acerte a Música</h1>

<p align="center">
  Ouça <b>0,1 segundo</b>… e vá liberando mais se precisar.<br>
  Um jogo de adivinhar músicas a partir de playlists do Spotify ou do Deezer, direto no navegador.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Spotify-1ED760?style=flat-square&logo=spotify&logoColor=white" alt="Spotify">
  <img src="https://img.shields.io/badge/Deezer-A238FF?style=flat-square&logo=deezer&logoColor=white" alt="Deezer">
  <img src="https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white" alt="Netlify">
</p>

## Como funciona

1. Cole o link de uma **playlist pública** do Spotify ou do Deezer.
2. Escolha o número de rodadas (5, 10, 20 ou infinito) e se o trecho começa **no refrão** ou **no início**.
3. A música toca por apenas **0,1 s**. Não reconheceu? Pule para liberar mais tempo: 0,5 s, 1 s, 5 s e 10 s.
4. Quanto mais cedo você acertar, mais pontos ganha (de **100** até **20** por música).

No fim aparecem os acertos, o acerto mais rápido, o tempo médio e a maior sequência, com um botão para compartilhar o resultado.

## Destaques

- 🔥 **Detecção do refrão**: o jogo analisa a prévia com a **Web Audio API**, encontra o trecho de maior energia sonora e alinha o corte com a batida mais forte.
- ✂️ **Corte preciso** do áudio, mesmo em trechos de 0,1 segundo.
- 🎧 **Dois modos de áudio**:
  - **Prévia de 30 s**, que não precisa de login;
  - **Música completa** pelo Spotify Web Playback SDK, com login de conta Premium.
- 💾 Lembra as playlists usadas recentemente e o volume escolhido.
- 📱 Layout responsivo, funciona no celular.

## Como rodar

O projeto é uma página única (`index.html`), sem frameworks nem build.

- **Netlify**: publique a pasta. O arquivo `_redirects` repassa `/api/embed/*` para o Spotify, o que permite ler as playlists sem bloqueio de CORS.
- **Música completa (opcional)**: crie um app em [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard), marque *Web API* e *Web Playback SDK*, adicione a URL do site em *Redirect URIs* e cole o Client ID na tela do jogo.

---

<p align="center">Feito por <a href="https://github.com/MatheusF171">Matheus Fellipe</a>.</p>
