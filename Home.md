## Nome (Name): 
* IoT_Cloud_BR

## Objetivo (Purpose): 
* O objetivo deste projeto é implementar uma plataforma de nuvem que interaja com dispositivos IoT tanto para recebimento de valores mensurados, como da configuração a ser empregada. O objetivo é construir uma solução cuja configuração parta de especificações feitas no embarcado. 

## Entradas (Inputs): 
* Entrada Embarcado: Sensor de temperatura DHT11 
* Entrada Nuvem: 
  * Parâmetros de Configuração provenientes do Embarcado
  * Valores sensoriados provenientes do embarcado 


## Saídas (Outputs): 
* URL com os dados do sensor desejado, cujo formato de exibição foi definido

## Funcionalidades (Functions): 
* A funcionalidade consiste em receber dados de um sensor de entrada do embarcado neste caso um DHT11 e postar estes dados em um banco dados que será acessado através de uma aplicação web para demonstrar estes valores.
