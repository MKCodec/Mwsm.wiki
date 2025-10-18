# 🧩 Instalação do Mwsm

A instalação do **Mwsm** pode ser feita diretamente no **MkAuth** ou em uma CT do Proxmox (**Ubuntu**).  
O processo é **automatizado**, identificando o ambiente e aplicando as configurações necessárias.

---

## 🔹 Identificando o ambiente

Antes de começar, verifique **onde o Mwsm será instalado**:

- 🧱 **MkAuth:** instale diretamente pelo terminal via PuTTY/SSH.  
- 💻 **Ambiente externo (Ubuntu/Proxmox):** é necessário executar a **pré-instalação no MkAuth** antes de iniciar o gerenciador.

---

## 🔹 Instalação no MkAuth

Acesse o terminal do MkAuth (via **PuTTY** ou **SSH**) e execute o comando abaixo:

```bash
bash <(wget -qO- "https://raw.githubusercontent.com/MKCodec/Mwsm/main/bash/setup.sh?nocache=$(date +%s)")
```

O **Gerenciador Mwsm** será iniciado automaticamente, detectará a versão e instalará o arquivo `titulo.api`.  
Em seguida, o menu principal será exibido:

![Menu do instalador](https://raw.githubusercontent.com/MKCodec/Mwsm/main/img/menu-mwsm.png)

Selecione a opção **1 - Instalar** e aguarde até que o processo seja concluído.  
⏳ A instalação pode levar alguns minutos, dependendo da conexão e do desempenho do servidor.

---

## 🔹 Instalação no CT Ubuntu

Caso o **Mwsm** seja instalado em outro ambiente, execute primeiro o comando de **pré-instalação** no MkAuth:

```bash
cd ~ && sudo wget https://raw.githubusercontent.com/MKCodec/MkAuth-API/main/titulo.api -O /opt/mk-auth/api/titulo.api
```

Após isso, no servidor desejado, rode o mesmo instalador:

```bash
bash <(wget -qO- "https://raw.githubusercontent.com/MKCodec/Mwsm/main/bash/setup.sh?nocache=$(date +%s)")
```

O gerenciador detectará o ambiente automaticamente e aplicará as configurações corretas.

---

## 🔹 Instalação via Docker

Se preferir utilizar o Docker, acesse o guia completo de instalação no link abaixo:

👉 [Instalação do Mwsm com Docker](https://github.com/MKCodec/Mwsm/wiki/Instala%C3%A7%C3%A3o-via-Docker) 🐳

---

## 🔹 Configuração no MkAuth

Após a instalação, acesse o painel do **MkAuth**:

> **Menu:** Provedor → API do Usuário

1. Habilite a opção **GET** no endpoint `titulo.api`  
2. Clique em **Gravar**

![Tela de configuração do MkAuth](https://raw.githubusercontent.com/MKCodec/Mwsm/main/img/mkauth-api.png)

Em seguida, copie os dados de acesso exibidos:

- **TUNEL**
- **CLIENT**
- **SECRET**

⚠️ **Atenção:** Esses dados são restritos e devem ser mantidos em sigilo.  

![Credenciais MkAuth](https://raw.githubusercontent.com/MKCodec/Mwsm/main/img/mkauth-credenciais.png)

---

## 🔹 Pós-instalação

Ao finalizar a instalação e selecionar a opção **0 (sair)** no menu do instalador, o log do **Mwsm** será iniciado automaticamente.  
As primeiras linhas indicarão o endereço do servidor:

```
Server Running on *192.168.3.250:8000
```

Caso o log não apareça, use manualmente o comando:

```bash
pm2 log 0
```

![Log do Mwsm](https://raw.githubusercontent.com/MKCodec/Mwsm/main/img/mwsm-log.png)

---

## 🔹 Conectando o WhatsApp

Com o **IP:porta** identificado, acesse o endereço pelo navegador.  
O **WebAdmin** será carregado exibindo um **QR Code**.

No celular, abra o **WhatsApp**, toque nos **três pontos (⋮)** → **Dispositivos conectados** → **Conectar dispositivo**  
e **escaneie o QR Code** exibido na tela do Mwsm.

![QRCode aguardando leitura](https://raw.githubusercontent.com/MKCodec/Mwsm/main/img/mwsm-qrcode.png)

Após a leitura, o painel mostrará o status de conexão:

![Conexão estabelecida com sucesso](https://raw.githubusercontent.com/MKCodec/Mwsm/main/img/mwsm-connected.png)

---

## 🔹 Criando o Token de acesso

Com o WhatsApp vinculado, envie uma mensagem para o **número conectado** contendo:

```
token:1234567
```

> Onde `token:` é o comando e `1234567` é a senha que você deseja definir.  
> ⚠️ Crie uma senha segura de 7 dígitos — ela será usada para autenticação no painel e integração com o MkAuth.

---

## 🔹 Configurando a API

No **WebAdmin**, clique em **Settings**, insira a senha criada e vá até a aba inferior **API**.

![Tela de configurações](https://raw.githubusercontent.com/MKCodec/Mwsm/main/img/mwsm-settings.png)

Na aba **API**, insira os dados copiados anteriormente do MkAuth:

- **TUNEL** → no campo de `Tunel`
- **CLIENT** → no campo `Client`  
- **SECRET** → no campo `Secret`

E informe também o **domínio** onde seu MkAuth está hospedado (com certificado SSL ativo).

![Tela API configurada](https://raw.githubusercontent.com/MKCodec/Mwsm/main/img/mwsm-api.png)

---

## 🔹 Sincronizando o Mwsm

Acesse no **MkAuth** o caminho:

> **Opções → Servidor de WhatsApp**

![Menu do MkAuth](https://raw.githubusercontent.com/MKCodec/Mwsm/main/img/mkauth-opcoes.png)

Em seguida, clique na aba **Servidor** e configure conforme abaixo:

- **Usar:** Aplicativos Externos  
- **Aplicações:** whatsapp-web.js e Outros  
- **Servidor:** `ip:porta` do seu Mwsm  
- **Conta:** `admin`  
- **Senha:** `1234567` (aquela criada via WhatsApp)

![Configuração do servidor WhatsApp](https://raw.githubusercontent.com/MKCodec/Mwsm/main/img/mkauth-servidor.png)

Clique em **Gravar** — e sua integração estará completa. 🎯

---

## 🔹 Conclusão

Após a configuração, o **Mwsm** estará completamente integrado ao **MkAuth**.  
A comunicação entre os sistemas será estabelecida automaticamente, permitindo o envio de mensagens, logs e notificações em tempo real.

✅ O gerenciador pode agora ser acessado e utilizado normalmente através do painel web.  
🟢 **Próximo passo:** configurar timers, mensagens automáticas e respostas inteligentes.
