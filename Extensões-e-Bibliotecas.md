Neste tópico é que Delégua nasceu. 

Égua, até a versão 1.2.0, tinha duas bibliotecas apenas: tempo e eguamat. Ambas vivem no código-fonte da linguagem. Novos métodos e funcionalidades, portanto, requerem uma atualização na linguagem como um todo. 

Em Delégua Node, cada biblioteca pode ou não ser um pacote NPM, desenvolvido à parte. Isso permite não apenas usar os mais de 1.5 milhões de pacotes do ecossistema do NPM, mas também qualquer pessoa começar sua própria biblioteca sem precisar da equipe do Delégua para fazê-lo. 

Atualmente, as duas bibliotecas originais de Égua foram portadas para pacotes NPM, para que possam ser usadas com Delégua:

- [`@designliquido/delegua-estatistica`](https://github.com/DesignLiquido/delegua-estatistica)
- [`@designliquido/delegua-fisica`](https://github.com/DesignLiquido/delegua-fisica)
- [`@designliquido/delegua-matematica`](https://github.com/DesignLiquido/delegua-matematica)
- [`@designliquido/delegua-tempo`](https://github.com/DesignLiquido/delegua-tempo)

Este pacote possui dependências de desenvolvimento com essas bibliotecas. No entanto, instalá-lo não instala as bibliotecas automaticamente. Para obter o núcleo e as bibliotecas, [você pode instalar a solução completa](https://github.com/DesignLiquido/delegua-completo) usando o comando:

```sh
npm i -g delegua
```

Para a conveniência dos desenvolvedores, não é preciso digitar o nome todo da biblioteca para realizar uma importação. Por exemplo:

```js
var m = importar('@designliquido/delegua-matematica')
m.raizQuadrada(9) // Imprime 3
```

Como existe uma padronização de nomes, apenas o nome que está depois de `@designliquido/delegua-` é suficiente para importar a biblioteca correspondente. Usando o exemplo anterior:

```js
var m = importar('matematica')
m.raizQuadrada(9) // Imprime 3
```

# Importando bibliotecas

## Importação dinâmica

A função `importar()` em Égua permite a importação de outros arquivos com a extensão `.egua` e as bibliotecas-padrão. Em Delégua, `importar()` permite a importação de:

- Arquivos com a extensão `.delegua`;
- Arquivos com a extensão `.egua`;
- Bibliotecas do NPM.

No entanto, capacidades de análise semântica são reduzidas com este modo de importação.

Um exemplo de uso já foi mencionado no tópico anterior:

```js
var m = importar('matematica')
m.raizQuadrada(9) // Imprime 3
```

## Importação estruturada

Inspirada no TypeScript, a importação estruturada permite importar apenas alguns elementos de determinada biblioteca, através do operador de desestruturação de Delégua. Isso permite o uso do analisador semântico para uma melhor compreensão automatizada do código, ajudando a evitar erros antes que eles ocorram.

Usando como base o mesmo exemplo da importação dinâmica, podemos importar a biblioteca de matemática de Delégua da seguinte forma:

```js
importar tudo como m de 'matematica'
m.raizQuadrada(9) // Imprime 3
```

E se quisermos apenas o método `raizQuedrada`, e não o módulo inteiro de matemática, podemos fazer da seguinte forma:


```js
importar { raizQuadrada } de 'matematica'
raizQuadrada(9) // Imprime 3
```