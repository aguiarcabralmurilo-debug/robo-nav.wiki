# Montagem do Sensor Ultrassônico HC SR04

## O sensor ultrassônico HC-SR04 mede distâncias enviando ondas sonoras e calculando o tempo do eco. Ele funciona exatamente como um morcego ou o sonar de um submarino, usando sons agudos que o ouvido humano não consegue escutar.

<img width="515" height="353" alt="image" src="https://github.com/user-attachments/assets/690ce373-13d4-4a37-a6b7-2e2dad513d4b" />

## O processo em 3 passos

• Disparo: O pino Trig recebe um comando e emite um pulso de som ultrassônico.
• Eco: O som bate no obstáculo à frente e volta para o sensor.
• Cálculo: O pino Echo mede o tempo dessa viagem de ida e volta. O sistema multiplica esse tempo pela velocidade do som e divide por dois para achar a distância exata.

Conexões básicas

• VCC e GND: Ligam o sensor na energia (5V e negativo).
• Trig e Echo: Enviam o som e recebem o tempo do eco.
