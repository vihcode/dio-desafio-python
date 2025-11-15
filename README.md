# Simulação de Ransomware e Keylogger em Python

Este projeto foi desenvolvido como parte do desafio do curso. O objetivo foi entender, na prática, o funcionamento de um ransomware e de um keylogger de forma simulada, usando apenas arquivos de teste e ambiente controlado.

## Objetivos

* Criar um ransomware simulado que faça:

*  uso de arquivos de teste;

*  uma “criptografia” simples apenas para demonstração;

*  geração de uma mensagem de resgate;

*  processo de “descriptografia” para restaurar os arquivos.

* Criar um keylogger simulado para fins de estudo:

*  registrar teclas em um arquivo .txt;

*  simular o envio automático das informações (somente simulação).

*  Registrar o processo e entender como esses tipos de malware funcionam na prática.

## Ransomware Simulado

Foi criado um script em Python que trabalha apenas com arquivos de teste.
O script percorre a pasta escolhida, altera o conteúdo dos arquivos de forma simulada, gera uma nota de resgate e possui a função de reverter o processo.

A intenção é entender a lógica básica: localizar arquivos, modificar dados, deixar instruções e restaurar depois.

## Keylogger Simulado

Foi criado outro script em Python que registra teclas digitadas e salva em um arquivo de texto.
Também foi incluída uma simulação de envio das informações, apenas para demonstrar como esse tipo de malware costuma funcionar.

Os testes foram feitos em máquina virtual, como recomendado.

## Medidas de Defesa Estudadas

Durante o desafio foram analisadas técnicas de prevenção e defesa, como:

* uso de antivírus ou EDR;

* firewall configurado corretamente;

* análise prévia em sandbox;

* realização de backups regulares;

* conscientização dos usuários sobre riscos e golpes.

* Essas práticas ajudam a reduzir impactos de ataques reais.

## Aprendizados

O projeto permitiu entender o funcionamento básico desses malwares, a importância de um ambiente seguro para testes e como aplicar medidas de proteção.
Também serviu para exercitar Python e a documentação do processo.
