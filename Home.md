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
* Aplicação em Nuvem deverá receber o JSON de configuração do embarcado e criar as respectivas entradas no Banco de Dados. No JSON de configuração do embarcado se terá a forma de exibição.
* Empregar UUID para identificar os embarcados
* A comunicação entre embarcado e Aplicação em Nuvem será por MQTT
* A Aplicação em Nuvem irá gerar uma URL aonde os valores publicados poderão ser lidos

