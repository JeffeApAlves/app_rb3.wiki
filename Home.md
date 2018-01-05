# 1. Configuração do ambiente de desenvolvimento

Editar o script .bashrc adicionando na variável de ambiente “PATH” os caminhos de cada toolchain.

`export PATH=$PATH:$HOME/toolchains/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin`

`export PATH=$PATH:$HOME/toolchains/linaro/gcc-linaro-6.2.1-2016.11-x86_64_arm-linux-gnueabihf/bin`

`export PATH=$PATH:$HOME/toolchains/x-tools/armv8-rpi3-linux-gnueabihf/bin`

Deixar ativo apenas um path por vez. Comentando com “#” os demais

# 2.	Testando o ambiente

Os toolchains utilizados nesse ambiente de desenvolvimento, serão executados em uma arquitetura x64, mas criara binários para uma arquitetura target do tipo ARM (core utilizado na raspberry). Portanto teremos um processo de cross-compile.

Utilizando o editor de texto “nano” foi criado o pequeno código de teste em um arquivo <work_space>/main.c

