# Calculadora de Carregamento

Aplicação web estática, sem servidor ou banco de dados. Funciona em celular, tablet e computador.

## Publicar gratuitamente no GitHub Pages

1. Entre em https://github.com e crie um repositório novo, por exemplo `calculadora-carretas`.
2. Deixe o repositório como **Public**.
3. Envie o arquivo `index.html` para a raiz do repositório.
4. Abra **Settings → Pages**.
5. Em **Build and deployment**, selecione **Deploy from a branch**.
6. Escolha a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
7. Aguarde a publicação. O GitHub mostrará o endereço do site na mesma tela, normalmente:
   `https://SEU-USUARIO.github.io/calculadora-carretas/`

## Regras implementadas

- Cada animal fornece 2 peças dianteiras e/ou 2 traseiras, conforme os tipos ativados.
- O peso por animal é a soma das médias selecionadas multiplicadas por 2.
- A quantidade de animais é arredondada para cima para atingir ou ultrapassar a meta.
- O número de peças por barra é calculado pela média total dividida pelas barras restantes e arredondado para o próximo número par.
- A aplicação alerta quando a orientação fica fora da faixa usual de 6 a 16 peças por barra.

## Observação operacional

A média de peças por barra é uma orientação global. Ela não define uma sequência física de distribuição nem garante por si só o pareamento das peças na montagem real da carga.
