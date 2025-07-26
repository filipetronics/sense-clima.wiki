Esse é o relatório de Projeto de desenvolvimento de um dispositivo que faz leituras periódicas de temperatura e umidade do ambiente.

Ele envia as informações para tópicos MQTT. A leitura de temperatura e umidade será realizada via sensor DHT22 conectado ao microcontrolador HTNB32L.

PROJETO SENSE CLIMA  
Nome completo: SenseClima – Estação Ambiental MQTT

2.1.Objetivo
Desenvolver um dispositivo embarcado capaz de realizar leituras periódicas de temperatura e
umidade do ambiente, utilizando o sensor DHT22, e enviar essas informações via MQTT para um
broker remoto. O projeto deverá obrigatoriamente utilizar o microcontrolador iMCP HTNB32L e ser
alimentado por bateria, adotando práticas de economia de energia para aumentar sua autonomia.

2.2.Componentes Utilizados  
• Microcontrolador: iMCP HTNB32L  
• Sensor de temperatura e umidade: DHT22 (GPIO)  
• Conectividade: NB-IoT (via modem interno do HTNB32L)  
• Alimentação: Bateria recarregável (ex: Li-Ion 3.7 V)  
• Broker MQTT:  
o IP: 131.255.82.115  
o Porta: 1883  
• PCB personalizada: obrigatória para montagem do dispositivo final
  
2.3.Requisitos Funcionais  
2.3.1. Leitura do sensor DHT22  
• Capturar os valores de temperatura (em °C) e umidade relativa (%).  
• Validar os dados lidos; caso inválidos, publicar "NaN".  

2.3.2. Envio via MQTT  
• Publicar os dados nos tópicos padronizados (ver seção 2.4).  
• O envio dos dados deve ser feito em intervalos definidos pelo próprio desenvolvedor.  
