# Java · fundamentos e orientação a objetos

Os exemplos são independentes. Comece por `fundamentos` e depois compare o uso de herança nas contas bancárias com os exemplos de Singleton.

## Conteúdo

| Pasta | O que estudar | Revisão de origem |
| --- | --- | --- |
| [banco-digital](./banco-digital/) | Contas corrente e poupança, depósito, transferência e extrato. | [BancoDigitalJava](https://github.com/JacksonDenis/BancoDigitalJava/tree/1e5b97cc64d24efc72c24aaca337698a34a22a8b) |
| [fundamentos](./fundamentos/) | Estruturas de controle, métodos, classes, conversores e jogo de batalha naval. | [EstudoJava](https://github.com/JacksonDenis/EstudoJava/tree/fd478048f089cb38a66a969dcd3e22edd108fca1) |
| [padroes-de-projeto](./padroes-de-projeto/) | Três formas de inicializar um Singleton em Java. | [PadroesdeProjetoJAVA](https://github.com/JacksonDenis/PadroesdeProjetoJAVA/tree/b0fe18fd207e6101bc917b07136a3555d791924c) |

## Como executar

Com o JDK instalado, execute na raiz do repositório para compilar o exemplo bancário.

```sh
cd banco-digital
javac -encoding UTF-8 -d out *.java
java -cp out Main
```

O exemplo deposita 200 na conta corrente e transfere 100 para a poupança. É um exercício de orientação a objetos. O saldo usa `double` e as operações não implementam as regras de um sistema financeiro real.

## Histórico

Os links apontam para os commits usados na consolidação. Os repositórios originais preservam o histórico e as demais branches. Arquivos compilados e configurações locais de IDE foram omitidos.
