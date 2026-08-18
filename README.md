# Calculadora de Partidas Ranqueadas

## Descrição do projeto

Este projeto foi desenvolvido como parte de um desafio da DIO.

O programa recebe a quantidade de vitórias e derrotas de um jogador, calcula o saldo das partidas e informa o nível alcançado.

O saldo é calculado assim:

```text
saldo = vitórias - derrotas
```

## 1. Regras dos níveis

O nível é definido pela quantidade de vitórias:

|    Vitórias | Nível    |
| ----------: | -------- |
|      Até 10 | Ferro    |
|     11 a 20 | Bronze   |
|     21 a 50 | Prata    |
|     51 a 80 | Ouro     |
|     81 a 90 | Diamante |
|    91 a 100 | Lendário |
| 101 ou mais | Imortal  |

## 2. Tecnologias utilizadas

* JavaScript
* Node.js
* Git
* GitHub
* Visual Studio Code

## 3. Como executar

Primeiro, clone o repositório:

```bash
git clone https://github.com/jarlooliveira-sketch/dio-calculadora-partidas-ranqueadas.git
```

Entre na pasta do projeto:

```bash
cd dio-calculadora-partidas-ranqueadas
```

Execute o arquivo com o Node.js:

```bash
node index.js
```

Para testar outros valores, altere as variáveis `vitorias` e `derrotas` no arquivo `index.js`.

## 4. Exemplo de saída

Considerando:

```text
Vitórias: 30
Derrotas: 10
```

O resultado será:

```text
O Herói tem saldo de 20 e está no nível de Prata
```
