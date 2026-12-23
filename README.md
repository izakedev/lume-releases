<div align="center">

<img src="fotos/logo.png" width="180" alt="Logo do Lume">

# Lume

**Um player leve e bonito para o Spotify no Windows.**

### [⬇ Baixar para Windows](https://github.com/izakedev/lume-releases/releases/latest)

Precisa de Spotify Premium e de uma [chave grátis do Spotify](#como-começar), que você cria em poucos minutos.

</div>

O Lume toca a sua conta do Spotify em um programa próprio, com visual de vidro, seis temas e letra que acompanha a música.

![Tela inicial do Lume](fotos/inicio.webp)

## O que ele faz

### Toca do seu jeito

- Um clique toca a música, e o coração curte direto na lista.
- Busca de músicas, álbuns e artistas. `Ctrl K` abre de qualquer tela.
- Cria, renomeia e apaga playlists, e mostra a fila sempre ao lado.
- No **modo compacto**, vira um mini-player que fica por cima das outras janelas.

| Suas playlists | Letra que acompanha a música |
|---|---|
| ![Uma playlist aberta](fotos/playlist.webp) | ![Letra na tela Tocando agora](fotos/letra.webp) |

### Seis temas

Normal, Escuro, Claro, Aquário, Star Wars e Senhor dos Anéis. Os três últimos têm cena em movimento e ícones próprios, e até a barra da música muda.

![Tema Aquário](fotos/aquario.webp)

| Star Wars | Senhor dos Anéis |
|---|---|
| ![Tema Star Wars](fotos/star-wars.webp) | ![Tema Senhor dos Anéis](fotos/senhor-dos-aneis.webp) |

![Tema Claro](fotos/claro.webp)

### Gasta pouca memória

Tocando, o Lume usou cerca de **290 MB** de memória comprometida. No mesmo PC, o Spotify para Windows usou **1.152 MB**. Os temas com cena usam mais processador.

### Atalhos que funcionam em segundo plano

| Atalho | O que faz |
|---|---|
| `Ctrl Alt Espaço` | Toca ou pausa |
| `Ctrl Alt ←` e `Ctrl Alt →` | Troca de música |
| `Ctrl Alt ↑` e `Ctrl Alt ↓` | Muda o volume |

Se outro programa já usar o primeiro atalho, o Lume passa para `Ctrl Alt P`.

## Antes de baixar

- **Cada pessoa usa a própria chave do Spotify.** Ela é grátis, e o Lume mostra o passo a passo na primeira abertura.
- Precisa de **Spotify Premium** e de **Windows 10 ou 11 de 64 bits**.
- As letras vêm de um serviço que não é do Spotify, o que as regras dele não permitem. O Spotify pode bloquear o programa por isso.

## Como começar

1. Na [página de download](https://github.com/izakedev/lume-releases/releases/latest), escolha o arquivo que termina em **`setup.exe`**, que instala o programa. O que termina em **`portable.exe`** abre sem instalar.
2. Abra o Lume e clique em **Abrir o painel**. Entre no Spotify e escolha **Create app**.
3. Escreva um nome e uma descrição, que podem ser qualquer um. Em **Redirect URIs**, cole `http://127.0.0.1:8898/callback` e salve. Se aparecerem opções de API, marque **Web API** e **Web Playback SDK**.
4. Copie o **Client ID** do app que você criou, cole no Lume e clique em **Continuar**. Não use o Client Secret: o Lume não precisa dele.
5. Clique em **Entrar com Spotify** e escolha uma música.

![Tela que pede a chave, com o passo a passo](fotos/chave.webp)

**Deu erro no navegador?** Volte ao Lume, clique em **Trocar a chave** e confira o Client ID. Veja também se o endereço do passo 3 está igual no painel.

**O Windows pode mostrar um aviso**, porque o programa não tem certificado pago. Confira se você baixou desta página. Se sim, escolha **Mais informações → Executar assim mesmo**.

## Privacidade

- O Lume nunca vê sua senha. O login acontece no navegador, na página do Spotify, e o acesso fica guardado no Gerenciador de Credenciais do Windows.
- O programa não traz a chave de ninguém. A sua fica só no seu PC.
- Uma cópia das suas listas fica no PC, para abrir rápido.
- Com a aba **Letra** aberta, o [LRCLIB](https://lrclib.net) recebe artista, música, álbum e duração, e nada da sua conta.

---

Projeto independente, sem ligação com o Spotify, Star Wars ou O Senhor dos Anéis. As marcas são dos seus donos. O código do programa não é público. As fotos usam músicas, capas e nomes inventados.
