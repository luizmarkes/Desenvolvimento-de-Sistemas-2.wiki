# Cenário de negócio / Concepção:

## 1. O problema ou oportunidade percebida;
* Desde o fim da pandemia da COVID-19, houve um aumento significativo no número de pessoas que começaram a realizar atividade física. Esse aumento deve-se ao número de pessoas que buscam maior qualidade de vida, ou algum objetivo específico, não se limitando a um único perfil, tendo pessoas de todas as idades realizando todo tipo de atividade física. 

## 2. A razão ou justificativa para esta demanda;
* Com o aumento no número de pessoas que estão realizando atividade física, houve também o aumento e a necessidade de concentrar em um único lugar a organização dos treinos que essas pessoas realizam. 

## 3. A descrição sucinta do produto de software que será produzido;
* O produto de software a ser produzido é um app mobile para que o usuário ou o treinador possa cadastrar e organizar o treino, podendo acompanhar a evolução ao longo do tempo. 

## 4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto;
* Usuário
* Treinador

## 5. Identifique os principais critérios de qualidade para o produto.
* Os critérios de qualidade são definidos pelo quão bem o aplicativo conseguirá organizar o treino do usuário. De forma que seja simples e prático para o usuário visualizar o seu treino e acompanhar seu histórico.

***

# Modelo de caso de uso:

## 1. Identificar casos de uso de negócio por ator (cumprir metas do usuário);

Usuário:
- Registrar conta
- Realizar login
- Criar treino
- Modificar treino
- Acompanhar histórico de treino

Treinador:
- Registrar conta
- Realizar login
- Conectar com usuário
- Criar treino para o usuário
- Modificar treino para o usuário
- Acompanhar histórico de treino do usuário 

## 2. Descrever os casos de uso de forma resumida;

Registrar conta
>Criar conta dentro do aplicativo

Realizar login
>Entrar com a conta já cadastrada dentro do aplicativo

Conectar com usuário
>O treinador envia para o usuário uma solicitação de conexão; para que ele possa criar um treino, acompanhar o histórico e modificá-lo

Criar treino
>Criar dentro do aplicativo o treino: quais exercícios terão, número de séries, repetições, descanso.

Criar treino para o usuário
>Criar dentro do aplicativo o treino para o usuário: quais exercícios terão, número de séries, repetições, descanso.

Modificar treino
>Depois do treino já criado, será possível modificar ele e alterar o que desejar

Modificar treino para o usuário
>Depois do treino do usuário já criado, será possível modificar ele e alterar o que desejar

Acompanhar histórico de treino
>Será possível acompanhar o histórico dos treinos realizados ou não anteriormente

Acompanhar histórico de treino do usuário 
>Será possível acompanhar o histórico dos treinos realizados ou não anteriormente do usuário

## 3. Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;
![UC01](https://github.com/luizmarkes/Desenvolvimento-De-Sistemas-2/assets/91578780/407bebcd-0ee6-4812-928c-8055b1839627)

## 4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.
![TG1 drawio](https://github.com/luizmarkes/Desenvolvimento-De-Sistemas-2/assets/91578780/ff12e004-026c-4dac-8305-3af4724ce4fc)
