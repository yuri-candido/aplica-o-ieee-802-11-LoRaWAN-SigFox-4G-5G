### Aplicação embarcada utilizando o Raspberry Pi Pico W capaz de:
- Criar uma rede Wi-Fi local (Access Point);
- Executar um servidor HTTP embarcado;
- Controlar um LED, conectado no GPIO13, por meio do navegador web;
- Exibir na interface web a temperatura interna do microcontrolador RP2040;
- Exibir mensagens de depuração no terminal USB.

### Componentes
- LED físico ligado ao GPIO 13;
- Uso do ADC canal 4 para leitura da temperatura;
- Página HTML dinâmica com `snprintf()`;
- Servidor TCP rodando na porta 80;
- Respostas HTTP com `tcp_write()`;
- Debug no terminal via `printf()` usando `pico_stdio_usb`.
