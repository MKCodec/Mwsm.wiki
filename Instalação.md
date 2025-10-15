# 🧩 Instalação do Mwsm

A instalação do **Mwsm** pode ser feita diretamente no **MkAuth** ou em uma CT do Proxmox (**Ubuntu**).  
O processo é **automatizado**, identificando o ambiente e aplicando as configurações necessárias.

---

## 🔹 Identificando o ambiente de instalação

Antes de começar, verifique **onde o Mwsm será instalado**:

- 🧱 **MkAuth:** instale diretamente pelo terminal via PuTTY/SSH.  
- 💻 **Ambiente externo (Ubuntu/Proxmox):** é necessário executar a **pré-instalação no MkAuth** antes de iniciar o gerenciador.

---

## 🔹 Instalação direta no MkAuth

Acesse o terminal do MkAuth (via **PuTTY** ou **SSH**) e execute o comando abaixo:

```
bash <(wget -qO- "https://raw.githubusercontent.com/MKCodec/Mwsm/main/bash/setup.sh?nocache=$(date +%s)")
```

O **Gerenciador Mwsm** será iniciado automaticamente, detectará a versão e instalará o arquivo `titulo.api`.  
Em seguida, o menu principal será exibido:

![Menu do instalador](https://raw.githubusercontent.com/MKCodec/Mwsm/main/img/menu-mwsm.png)

Selecione a opção **1 - Instalar** e aguarde até que o processo seja concluído.  
⏳ A instalação pode levar alguns minutos, dependendo da conexão e do desempenho do servidor.

---

## 🔹 Instalação em ambiente externo (Ubuntu/Proxmox)

Caso o **Mwsm** seja instalado em outro ambiente, execute primeiro o comando de **pré-instalação** no MkAuth:

```
cd ~ && sudo wget https://raw.githubusercontent.com/MKCodec/MkAuth-API/main/titulo.api -O /opt/mk-auth/api/titulo.api
```

Após isso, no servidor desejado, rode o mesmo instalador:

```
bash <(wget -qO- "https://raw.githubusercontent.com/MKCodec/Mwsm/main/bash/setup.sh?nocache=$(date +%s)")
```

O gerenciador detectará o ambiente automaticamente e aplicará as configurações corretas.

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

⚠️ **Atenção:**  Esses dados são restritos e devem ser mantidos em sigilo.  

![Credenciais MkAuth](https://raw.githubusercontent.com/MKCodec/Mwsm/main/img/mkauth-credenciais.png)

---

## 🔹 Conclusão

Após a configuração, o **Mwsm** estará completamente integrado ao **MkAuth**.  
A comunicação entre os sistemas será estabelecida automaticamente, permitindo o envio de mensagens, logs e notificações em tempo real.

✅ O gerenciador pode agora ser acessado e utilizado normalmente através do painel web.  
🟢 **Próximo passo:** configurar tokens, mensagens automáticas e respostas inteligentes.
