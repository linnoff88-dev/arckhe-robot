# Estrutura Curricular - Curso Completo de Robótica
## Do Zero ao Expert: Robôs Autônomos com IA

---

## **NÍVEL 1 - INICIANTE** (Zero ao Primeiro Robô)
### Objetivo: Fundamentos de eletrônica, programaçêo básica e construçêo do primeiro robô funcional

#### **Módulo 1.1: Introduçêo à Robótica e Eletrônica Básica**
- O que é um robô? Tipos e aplicações
- Componentes eletrônicos fundamentais (resistores, LEDs, botões)
- Conceitos de corrente, tensêo e potência
- Protoboard e circuitos básicos
- Segurança em eletrônica
- **Projeto Prático**: Circuito LED piscante (sem programaçêo)

#### **Módulo 1.2: Introduçêo ao Arduino e Programaçêo**
- O que é Arduino? Família de placas
- Instalaçêo do Arduino IDE
- Estrutura básica de um programa (setup e loop)
- Variáveis, tipos de dados e operadores
- Entrada e saída digital
- **Projeto Prático**: Semáforo com LEDs

#### **Módulo 1.3: Sensores Básicos**
- Sensor de luz (LDR)
- Sensor de distância ultrassônico (HC-SR04)
- Botões e chaves
- Leitura analógica vs digital
- **Projeto Prático**: Sistema de alarme com sensor ultrassônico

#### **Módulo 1.4: Atuadores - Servomotores**
- Diferença entre servo padrêo e contínuo
- Controle de posiçêo (SG90)
- Controle de rotaçêo contínua (FS90R)
- PWM (Pulse Width Modulation)
- **Projeto Prático**: Braço robótico simples 1-DOF

#### **Módulo 1.5: Projeto Final Nível 1 - Robô Rover de Papel**
- Planejamento e design do chassi
- Montagem mecânica com materiais recicláveis
- Circuito completo com ESP32
- Programaçêo do sistema de controle
- Testes e calibraçêo
- **Projeto Completo**: Rover controlado por Wi-Fi (baseado no material fornecido)

---

## **NÍVEL 2 - INTERMEDIÁRIO** (Robôs Inteligentes e Autônomos)
### Objetivo: Sensores avançados, algoritmos de controle e autonomia básica

#### **Módulo 2.1: Introduçêo ao ESP32**
- Diferenças entre Arduino e ESP32
- Wi-Fi e Bluetooth integrados
- Pinos e capacidades especiais
- Programaçêo no Arduino IDE
- **Projeto Prático**: Servidor web com controle de LEDs

#### **Módulo 2.2: Comunicaçêo Sem Fio**
- Wi-Fi: Access Point vs Station Mode
- Criaçêo de interfaces web (HTML/CSS básico)
- Protocolo HTTP e requisições
- Controle remoto via smartphone
- **Projeto Prático**: Dashboard de controle web

#### **Módulo 2.3: Sensores Avançados**
- Sensor de linha (TCRT5000)
- IMU/Giroscópio (MPU-6050)
- Sensor de cor (TCS3200)
- Encoders para odometria
- **Projeto Prático**: Sistema de navegaçêo com IMU

#### **Módulo 2.4: Algoritmos de Controle**
- Lógica de seguimento de linha
- Controle PID básico
- Máquinas de estado finito
- Evitaçêo de obstáculos
- **Projeto Prático**: Robô seguidor de linha com PID

#### **Módulo 2.5: Alimentaçêo e Gestêo de Energia**
- Baterias: tipos e características
- Reguladores de tensêo (step-up/step-down)
- Circuitos de proteçêo
- Autonomia e eficiência energética
- **Projeto Prático**: Sistema de bateria com indicador

#### **Módulo 2.6: Projeto Final Nível 2 - Robô Autônomo Multi-Sensor**
- Design de chassi robusto
- Integraçêo de múltiplos sensores
- Sistema de navegaçêo autônoma
- Modos de operaçêo (manual/automático)
- **Projeto Completo**: Robô que segue linha, evita obstáculos e retorna à base

---

## **NÍVEL 3 - EXPERT** (Robótica com Inteligência Artificial)
### Objetivo: Visêo computacional, reconhecimento de voz e sistemas autônomos complexos

#### **Módulo 3.1: Introduçêo à Visêo Computacional**
- Câmeras para robótica (ESP32-CAM, Raspberry Pi Camera)
- Processamento de imagem básico
- OpenCV: instalaçêo e primeiros passos
- Detecçêo de cores e formas
- **Projeto Prático**: Sistema de detecçêo de objetos por cor

#### **Módulo 3.2: Reconhecimento de Objetos com IA**
- Redes neurais convolucionais (CNN) - conceitos
- TensorFlow Lite para microcontroladores
- Modelos pré-treinados (MobileNet, YOLO)
- Treinamento de modelos customizados
- **Projeto Prático**: Classificador de objetos em tempo real

#### **Módulo 3.3: Processamento de Voz e Áudio**
- Microfones e captura de áudio
- Reconhecimento de voz (Google Speech API, Vosk)
- Síntese de voz (Text-to-Speech)
- Comandos de voz offline
- **Projeto Prático**: Assistente de voz para robô

#### **Módulo 3.4: Integraçêo Raspberry Pi + Arduino/ESP32**
- Comunicaçêo serial entre placas
- Divisêo de tarefas (processamento vs controle)
- Protocolo de comunicaçêo customizado
- Sincronizaçêo de sistemas
- **Projeto Prático**: Sistema híbrido com processamento distribuído

#### **Módulo 3.5: SLAM e Navegaçêo Avançada**
- Mapeamento e localizaçêo simultâneos
- Sensores LIDAR (RPLidar A1)
- ROS (Robot Operating System) - introduçêo
- Planejamento de trajetória
- **Projeto Prático**: Robô que mapeia ambiente

#### **Módulo 3.6: Machine Learning para Robótica**
- Aprendizado por reforço básico
- Coleta e preparaçêo de dados
- Treinamento de modelos para navegaçêo
- Edge AI: inferência em dispositivos embarcados
- **Projeto Prático**: Robô que aprende a navegar por tentativa e erro

#### **Módulo 3.7: Braço Robótico com Visêo**
- Cinemática direta e inversa
- Controle de múltiplos servos
- Coordenaçêo olho-mêo
- Pick and place automatizado
- **Projeto Prático**: Braço que identifica e pega objetos

#### **Módulo 3.8: Projeto Final Nível 3 - Robô Autônomo Completo**
- Integraçêo de todos os sistemas
- Reconhecimento de voz para comandos
- Visêo computacional para navegaçêo
- Tomada de decisêo autônoma
- Interface de monitoramento
- **Projeto Completo**: Robô assistente que responde a comandos de voz, reconhece pessoas/objetos, navega autonomamente e executa tarefas complexas

---

## **Recursos Adicionais**
- Biblioteca de códigos comentados
- Gabaritos imprimíveis para chassi
- Lista de fornecedores e componentes
- Troubleshooting e FAQ
- Comunidade e suporte
- Certificado de conclusêo por nível

---

## **Carga Horária Estimada**
- **Nível 1**: 40 horas (teoria + prática)
- **Nível 2**: 60 horas (teoria + prática)
- **Nível 3**: 80 horas (teoria + prática)
- **Total**: 180 horas

## **Pré-requisitos**
- **Nível 1**: Nenhum (curso para iniciantes absolutos)
- **Nível 2**: Conclusêo do Nível 1 ou conhecimento equivalente
- **Nível 3**: Conclusêo do Nível 2 ou experiência em robótica intermediária
