O Problema: O "Gargalo" de Memória
O ESP32-C3 tem 4MB de Flash, mas o mapa de memória padrão (pelo PlatformIO) reserva pouco espaço para o sistema de
 arquivos (SPIFFS/LittleFS).

O Sintoma: O seu projeto (Firmware + Interface Web) ocupava mais de 1.4MB.

O Erro: Ao tentar subir os arquivos da página web, o uploadfs dava erro de "overflow" (tentando gravar onde não cabia)
 ou "mismatch" (o firmware não reconhecia a partição montada).

A Solução: Engenharia de Particionamento
O "coração" da correção foi criar um arquivo custom_partition.csv.

O que ele faz: Ele reconfigura o mapa de memória do ESP32. Em vez de seguir o padrão, nós dissemos ao chip:
 "Dê 2MB para o código (app0) e 256KB para os arquivos (spiffs)".

O ajuste crucial: Adicionamos a linha board_build.partitions = custom_partition.csv no platformio.ini. Sem isso,
 o compilador ignorava sua configuração e continuava usando o padrão.

O Processo de Recuperação (O "Pulo do Gato")
Para que isso funcionasse, não bastava mudar o arquivo; precisávamos "limpar o terreno" que estava corrompido:

pio run -t erase: Apagou toda a memória flash do ESP32, removendo vestígios de partições antigas e lixo de memória.

pio run -t upload: Gravou o novo firmware, agora seguindo o mapa de memória que criamos.

pio run -t uploadfs: Criou o novo sistema de arquivos (LittleFS/SPIFFS) no espaço que definimos na partição.

Por que a interface web "bugou"?
Descobrimos dois fatores críticos que nos levaram ao sucesso atual:

O Tamanho do Arquivo: O original era muito grande e tentamos comprimir (gzip), mas o servidor web do Grbl_ESP32 exigia um 
"cabeçalho" (header) especial para arquivos .gz que não estava habilitado.

A "Vitória" do Arquivo Puro: Como aumentamos o espaço da partição, pudemos subir o index.html 
original (sem compressão). Isso resolveu a "tela louca" e estabilizou a página de configurações.

Resumo do seu "Manual de Sobrevivência":
O que aprendemos:

Particionamento é rei: Sempre que um projeto ESP32 envolve WebServer (ESP3D/Grbl_ESP32), 
a primeira coisa a verificar é se o partition.csv comporta o tamanho da página web.

Erros de montagem: Se o uploadfs não funciona, apague tudo (erase) e comece do zero.

Servidor Web: Às vezes, o "simples" (arquivo puro) é mais robusto que o "complexo" (comprimido), 
especialmente em firmwares prontos que não possuem rotinas de descompressão automática.

#####

custom_partition.csv

# Name,   Type, SubType, Offset,  Size, Flags
nvs,      data, nvs,     ,        0x4000,
otadata,  data, ota,     ,        0x2000,
app0,     app,  ota_0,   ,        2M,
spiffs,   data, spiffs,  ,        256K,


#######

####
📝 Tradução dos Comentários do esp32_c3_write.h
Notas de Hardware:

MCU: ESP32-C3FH4 (Flash interna, RISC-V mononúcleo, 160MHz).

Drivers: A4988, configurados com 16 micro-passos.

Motores: PL15S-020 (Ângulo de passo de 18°, 20 passos/volta, fuso de avanço de 3mm).

Laser: Módulo PWM, entrada 5V.

Configurações de Pinos (GPIO):

X_STEP_PIN: GPIO 0

X_DIRECTION_PIN: GPIO 4

Y_STEP_PIN: GPIO 1

Y_DIRECTION_PIN: GPIO 5

STEPPERS_DISABLE_PIN: GPIO 10 (Todos os motores compartilham o mesmo pino de habilitação).

LASER_OUTPUT_PIN: GPIO 3 (PWM para intensidade do laser).

Parâmetros de Movimento e Precisão:

DEFAULT_X/Y_STEPS_PER_MM: 106.67 (Cálculo: 320 micro-passos / 3mm de avanço).

DEFAULT_X/Y_MAX_RATE: 3000 mm/min (Velocidade máxima conservadora para evitar perda de passos).

DEFAULT_X/Y_ACCELERATION: 100 mm/s² (Aceleração suave para reduzir vibração mecânica).

DEFAULT_X/Y_MAX_TRAVEL: 42.0 mm (Área de trabalho útil).

Configurações de Segurança e Lógica:

DEFAULT_LASER_MODE: 0 (Desligado por padrão, evita disparo acidental).

DEFAULT_STEPPER_IDLE_LOCK_TIME: 255 (Motores permanecem travados/energizados após o movimento para máxima precisão).

HOMING/LIMITS: Desabilitados (Não há chaves fim de curso conectadas atualmente).

###