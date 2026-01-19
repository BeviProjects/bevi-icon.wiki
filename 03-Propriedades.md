> <br />
> <b>A biblioteca de ícones da Bevi, possuem variantes, que são formas diferentes de utilizar um mesmo ícone, para trazer mais variedade na hora de criar uma aplicação com eles.</b>
> <br />
> <br />

<br />
<br />

# Nome

A propriedade `name` é a única propriedade obrigatória na hora de utilizar o Bevi Icon. Ela é responsável pelo nome do ícone em questão.
O nome de todos os ícones devem seguir o padrão [camelCase](https://en.wikipedia.org/wiki/Camel_case) de escrita, e pode conferir todos os ícones presentes na [biblioteca de ícones Bevi](https://beviicon-doc.netlify.app/icons).

### Exemplo

```jsx
  <BvIcon name="arrowSelectorTool" />
```

<br />

# Variante

Ao todo a biblioteca tem 4 variantes de ícones, são eles:

**Solid -** Ícones com uma cor única, também podem ser importados pela [biblioteca de fonte de ícones](https://github.com/BeviProjects/BeviIconFont).

<svg width="32" height="32" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
  <path d="M5.03978 10.1384L15.6731 16.285C15.8798 16.405 16.1331 16.405 16.3398 16.285L27.0131 10.1384C27.4531 9.885 27.4598 9.245 27.0131 8.985L17.4064 3.365C16.5798 2.87833 15.5531 2.87833 14.7198 3.365L5.03312 8.985C4.59312 9.245 4.59312 9.885 5.03312 10.1384H5.03978Z" fill="#222343"/>
  <path d="M5.02667 12.2185L14.66 17.6251C14.8733 17.7451 15 17.9651 15 18.2051V28.5185C15 29.0318 14.4467 29.3518 14 29.0985L4.33333 23.5251C4.12667 23.4051 4 23.1851 4 22.9451L4.02667 12.8051C4.02667 12.2985 4.57333 11.9785 5.02 12.2251L5.02667 12.2185Z" fill="#222343"/>
  <path d="M27.0133 12.3315L17.3533 17.5115C17.14 17.6248 17 17.8515 17 18.0982V28.5115C17 29.0248 17.5533 29.3448 18 29.0915L27.62 23.5182C27.8267 23.3982 27.9533 23.1782 27.9533 22.9448L27.9933 12.9248C27.9933 12.4182 27.46 12.0982 27.0133 12.3315Z" fill="#222343"/>
</svg>

<br />

**Duo -** Esses ícones possuem duas cores principais, não é permitido alterar as cores diretamente pelo css como ocorre nas outras variantes.

<svg width="32" height="32" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
  <path opacity="0.52" d="M5.03979 10.0468L15.6731 16.1934C15.8798 16.3134 16.1331 16.3134 16.3398 16.1934L27.0131 10.0468C27.4531 9.79345 27.4598 9.15345 27.0131 8.89345L17.4065 3.27345C16.5798 2.78678 15.5531 2.78678 14.7198 3.27345L5.03312 8.89345C4.59312 9.15345 4.59312 9.79345 5.03312 10.0468H5.03979Z" fill="#25CBDB"/>
  <path d="M5.02667 12.1269L14.66 17.5335C14.8733 17.6535 15 17.8735 15 18.1135V28.4269C15 28.9402 14.4467 29.2602 14 29.0069L4.33333 23.4335C4.12667 23.3135 4 23.0935 4 22.8535L4.02667 12.7135C4.02667 12.2069 4.57333 11.8869 5.02 12.1335L5.02667 12.1269Z" fill="#222343"/>
  <path opacity="0.52" d="M27.0133 12.24L17.3533 17.42C17.14 17.5333 17 17.76 17 18.0067V28.42C17 28.9333 17.5533 29.2533 18 29L27.62 23.4267C27.8267 23.3067 27.9533 23.0867 27.9533 22.8533L27.9933 12.8333C27.9933 12.3267 27.46 12.0067 27.0133 12.24V12.24Z" fill="#222343"/>
</svg>

<br />

**Dark -** Ícones dark são utilizados normalmente em fundos claros, para gerar mais contraste.

<svg width="32" height="32" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
  <path opacity="0.32" d="M5.03979 10.0468L15.6731 16.1934C15.8798 16.3134 16.1331 16.3134 16.3398 16.1934L27.0131 10.0468C27.4531 9.79345 27.4598 9.15345 27.0131 8.89345L17.4065 3.27345C16.5798 2.78678 15.5531 2.78678 14.7198 3.27345L5.03312 8.89345C4.59312 9.15345 4.59312 9.79345 5.03312 10.0468H5.03979Z" fill="#222343"/>
  <path d="M5.02667 12.1269L14.66 17.5335C14.8733 17.6535 15 17.8735 15 18.1135V28.4269C15 28.9402 14.4467 29.2602 14 29.0069L4.33333 23.4335C4.12667 23.3135 4 23.0935 4 22.8535L4.02667 12.7135C4.02667 12.2069 4.57333 11.8869 5.02 12.1335L5.02667 12.1269Z" fill="#222343"/>
  <path opacity="0.85" d="M27.0133 12.24L17.3533 17.42C17.14 17.5333 17 17.76 17 18.0067V28.42C17 28.9333 17.5533 29.2533 18 29L27.62 23.4267C27.8267 23.3067 27.9533 23.0867 27.9533 22.8533L27.9933 12.8333C27.9933 12.3267 27.46 12.0067 27.0133 12.24V12.24Z" fill="#222343"/>
</svg>

<br />

**Light -** Os ícones light são recomendados para fundos escuros, para gerar mais contraste.

<svg width="32" height="32" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
  <path d="M5.03979 10.0468L15.6731 16.1934C15.8798 16.3134 16.1331 16.3134 16.3398 16.1934L27.0131 10.0468C27.4531 9.79345 27.4598 9.15345 27.0131 8.89345L17.4065 3.27345C16.5798 2.78678 15.5531 2.78678 14.7198 3.27345L5.03312 8.89345C4.59312 9.15345 4.59312 9.79345 5.03312 10.0468H5.03979Z" fill="#25CBDB"/>
  <path opacity="0.32" d="M5.02667 12.1269L14.66 17.5335C14.8733 17.6535 15 17.8735 15 18.1135V28.4269C15 28.9402 14.4467 29.2602 14 29.0069L4.33333 23.4335C4.12667 23.3135 4 23.0935 4 22.8535L4.02667 12.7135C4.02667 12.2069 4.57333 11.8869 5.02 12.1335L5.02667 12.1269Z" fill="#25CBDB"/>
  <path opacity="0.52" d="M27.0133 12.24L17.3533 17.42C17.14 17.5333 17 17.76 17 18.0067V28.42C17 28.9333 17.5533 29.2533 18 29L27.62 23.4267C27.8267 23.3067 27.9533 23.0867 27.9533 22.8533L27.9933 12.8333C27.9933 12.3267 27.46 12.0067 27.0133 12.24V12.24Z" fill="#25CBDB"/>
</svg>

<br />

### Exemplo

```jsx
  <BvIcon name="arrowSelectorTool" variant="solid" />
  <BvIcon name="arrowSelectorTool" variant="duo" />
  <BvIcon name="arrowSelectorTool" variant="dark" />
  <BvIcon name="arrowSelectorTool" variant="light" />
```

<br />
<br />

# Weight

O weight é referênte a largura de alguns ícones, normalmente são ícones que são simples, feito apenas com linhas, normalmente ícones de setas. E não temos todos os ícones desse modelo em todos os weights ainda, então o componente irá indicar quando está correto, e quando está errado.

### Exemplo

```jsx
  <BvIcon name="arrowForward" weight={600} />
```

<br />
<br />

# Tamanho

O tamanho é como você deseja que o ícone apareça em tela. Por padrão todos os ícones possuem o tamanho de 32x32 pixels. Porém é possível alterar com width ou height desejado, após definir uma das propriedades, por exemplo width, por padrão o height será alterado também, e caso deseja definir tamanhos diferentes de width e de height, ele vai compreender e se adaptar.

### Exemplo

```jsx
  <BvIcon name="arrowSelectorTool" width={256} />
```

<br />
<br />

# Título

O título normalmente é utilizado seguindo as regras de [acessibilidade na web](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/SVG_In_HTML_Introduction#best_practices).

### Exemplo

```jsx
  <BvIcon name="arrowSelectorTool" title="Ícone de cubo" />
```
