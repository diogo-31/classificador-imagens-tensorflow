# Classificador de Imagens

Aplicacao web de classificacao de imagens usando TensorFlow.js e um modelo exportado pelo Teachable Machine.

## Treinamento e tecnologia

O treinamento do modelo foi realizado no [Teachable Machine](https://teachablemachine.withgoogle.com/train), usando a camera para capturar exemplos dos objetos e treinar suas classes. O modelo exportado e carregado no HTML com TensorFlow.js para usar a camera e classificar as imagens em tempo real.

## Executar localmente

Abra a pasta do projeto em um servidor local. A camera requer uma origem segura, como `localhost` ou HTTPS; abrir `index.html` diretamente pode impedir o acesso a ela.

Por exemplo, com Python instalado:

```powershell
py -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Publicar com GitHub Pages

1. Abra **Settings → Pages** no repositório.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/(root)`, depois salve.
4. Aguarde a publicacao e abra a URL indicada nessa pagina.

O modelo e carregado de `tm-my-image-model/`, relativo a pagina, e essa pasta precisa permanecer na raiz do site. A camera funciona em HTTPS.

> Embora o repositorio possa ser privado, o site do GitHub Pages e os arquivos do modelo podem ficar publicamente acessiveis. Confira a visibilidade do site antes de compartilhar a URL.
