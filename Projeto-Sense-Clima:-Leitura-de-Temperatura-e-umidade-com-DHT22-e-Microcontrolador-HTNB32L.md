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

2.3.3. Recebimento via MQTT  
• Escutar tópico MQTT para controle do intervalo de envio.  
• Atualizar o intervalo de leitura/transmissão caso receba comandos válidos.  
2.3.4. Economia de energia  
• O dispositivo deverá utilizar modo low power entre as leituras e transmissões.  
• Os desenvolvedores deverão determinar os melhores valores de intervalo entre leitura e envio  
para garantir o equilíbrio entre economia de energia e funcionalidade do sistema.  

2.4.Tópicos MQTT Padronizados

IMPORTANTE: Cada desenvolvedor deverá substituir <ambiente> pelo nome do local e <board> por
um identificador único para o dispositivo, ambos em letras minúsculas e sem espaços.  

<img width="1131" height="164" alt="image" src="https://github.com/user-attachments/assets/6b7cf627-d569-402b-b00e-3917ba1ee068" />

Neste caso, temos:

<img width="842" height="99" alt="image" src="https://github.com/user-attachments/assets/50e74858-ef5d-420d-b64d-63e33baf8e33" />

Abaixo, a imagem de como ficou a montagem no protoboard:

<img width="1012" height="589" alt="image" src="https://github.com/user-attachments/assets/a177fe7a-06a0-4951-9e4a-9fb3b89f5979" />
