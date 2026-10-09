# 🧠 Inteligência Artificial (IA)

O módulo de IA do **Mwsm** permite que o sistema interaja automaticamente com usuários, aprenda com perguntas anteriores e utilize **modelos de linguagem (LLMs)** via **OpenRouter** ou processamento local através de embeddings.

---

## 🚧 Ativação da IA

> ⚠️ **Atenção:**  
> Para utilizar o **modo de IA (Beta Test)**, é **obrigatório** criar um **token de acesso no [OpenRouter](https://openrouter.ai/)**.  
> Sem esse token, o sistema **não conseguirá se comunicar** com os modelos de IA hospedados na nuvem.

---

### 🔑 Como gerar o token

1. Acesse 👉 [https://openrouter.ai/](https://openrouter.ai/)  
2. Crie sua conta (Google, GitHub ou e-mail).  
3. Vá em **Settings → API Keys**.  
4. Clique em **“+ Create Key”**.  
5. Copie o token gerado (exemplo: `sk-or-v1-12345abcd...`).

---

### 💾 Inserindo o token
> **Menu:** Settings → AI Mode → TOKEN OPENROUTER

Insira o Token gerado no campo Token OpenRouter

![Menu do instalador](https://raw.githubusercontent.com/MKCodec/Mwsm/main/img/token_AIMenu.png)


| Campo | Descrição |
|-------|------------|
| **Token OpenRouter** | Chave de acesso ao servidor do OpenRouter. |
| **Artificial Intelligence** | Modelos de IA's Disponiveis. |
| **Mode** | Modo de Funcionamento da Inteligência da IA. |
| **Port** | Porta usada pelo serviço de aprendizado. |
| **UF** | Timezone utilizado pela IA. |
| **Prompt** | Comando para controlar o funcionamento da IA. |
| **Threshold** | Controle de Similaridade do aprendizado Local. |
| **Timeout** | Tempo de espera antes de descartar uma pergunta. |
| **Knowledge** | Maximo de registros permitidos no aprendizado local. |
| **Balance** | Saldo para utilização da IA no OpenRouter. |
| **Input** | Custo por pergunta da IA selecionada em `Artificial Intelligence`. |
| **Output** | Custo por resposta da IA selecionada em `Artificial Intelligence`. |
| **Brain** | Quantidade de registros gravados no aprendizado local. |

> ✅ **Dica:** A IA Beta Test só funcionará se o token estiver ativo e válido porem mesmo sem créditos vc consegue puxar faturas via Whatsapp.

---

## ⚙️ Configurações da IA

### ⚙️ `Mode`  
**Sugestão:** `Hybrid`  
**Descrição:** Define o modo de operação da IA:  
- `Cloud` = apenas nuvem (OpenRouter)  
- `Brain` = apenas local (sem aprendizado)  
- `Hybrid` = híbrido (usa nuvem + aprendizado local)  


---

### 🧠 `Artificial intelligence`  
**Descrição:** Define qual modelo de IA será utilizado para processar respostas automáticas e interações com usuários.**.  

---

#### 🟣 **Modelos**  
  - `Gemini Flash`
  - `GPT Mini`
  - `DeepSeek Chat`
  - `Claude Haiku`
  - `Mistral Small`
  - `Llama Instruct`
  - `Grok`
  - `Qwen Instruct`
  - `Perplexity Sonar`
  - `Amazon Nova Micro` <- menor custo/beneficio

**Obs:** Ao navegar entre as opções, note que os campos Imput e Output mudam, esse é o custo por milhão de tokens, onde cada token equivale a 2/3 letras.  

**Balance:** `"Seu saldo na OpenRouter"`  
**Imput:** `"Valor de cada milhão de tokens utilizados na pergunta"`  
**OutPut:** `"Valor de cada milhão de tokens utilizados na resposta"`   

---

### 🎯 `Threshold`  
**Valor padrão:** `0.75`  
**Descrição:** Define o grau mínimo de similaridade entre perguntas para considerar uma resposta local. (Recomendado entre 0.5 e 0.9.)  

---

### 💬 `Prompt`  
**Valor padrão:** `"Você é um atendente de suporte técnico de um provedor de internet."`  
**Descrição:** Comando enviado à IA em todas as requisições.  


---

### ⏱️ `Timeout`  
**Valor padrão:** `15`  
**Descrição:** Tempo máximo de espera pela resposta do OpenRouter.  


---

### 📚 `Knowledge`  
**Valor padrão:** `1` <- equivalente a 1 mil
**Descrição:** Limite máximo de registros de aprendizado armazenados localmente.  

---

### 🌐 `Server`  
**Valor padrão:** `127.0.0.1` <- Opção Oculta 
**Descrição:** Host do servidor de embeddings (Python).  

---

### 🔌 `Port`  
**Valor padrão:** `5005`  
**Descrição:** Porta usada pelo servidor Python de embeddings.  

**Alterar via SQLite:**  
```bash
sqlite3 /var/api/Mwsm/mwsm.db "UPDATE options SET mwsmport = 5005 WHERE id = 1;" ".exit"
```

---

### 🕒 `Timezone - UF`  
**Descrição:** UF usada para ajustar saudações dinâmicas (bom dia/tarde/noite).  

---

## 🧩 Brain - Aprendizado Local

Armazena o aprendizado local (somente ativo com `Hybrid`).  

**Campos principais:**  
- `question` → pergunta feita pelo usuário  
- `answer` → resposta gerada  
- `embedding` → vetor de embedding (256 posições)  
- `usage_count` → número de reutilizações  
- `source` → `"local"` ou `"cloud"`  

**Excluir aprendizado específico:**  
`Clique na lixeira na Opção Brain`

---

## 💬 Palavras-chave  

Define as palavras que identificam temas relevantes para resposta da IA.  

**Valores padrão:**  
```
internet
conexão
wifi
velocidade
suporte
```

> ⚠️ **Somente leitura:** O sistema apenas lê (SELECT) — não grava nem altera automaticamente.  

**Adicionar palavra-chave manualmente:**  
```bash
sqlite3 /var/api/Mwsm/mwsm.db "INSERT INTO keywords (filter) VALUES ('roteador');" ".exit"
```

---

## 👋 Cumprimentos

Contém as palavras reconhecidas como cumprimentos automáticos.  

**Valores padrão:**  
```
oi
olá
bom dia
boa tarde
boa noite
```

> ⚠️ **Somente leitura:** O código apenas lê via SELECT, sem executar INSERT, UPDATE ou DELETE.  

**Adicionar novo cumprimento manualmente:**  
```bash
sqlite3 /var/api/Mwsm/mwsm.db "INSERT INTO greetings (word) VALUES ('boa madrugada');" ".exit"
```

---

## 👋 Agradecimentos

Contém as palavras reconhecidas como agradecimentos automáticos.  

**Valores padrão:**  
```
ok
obrigado
certo
```

> ⚠️ **Somente leitura:** O código apenas lê via SELECT, sem executar INSERT, UPDATE ou DELETE.  

**Adicionar novo cumprimento manualmente:**  
```bash
sqlite3 /var/api/Mwsm/mwsm.db "INSERT INTO endofdiscussion (word) VALUES ('positivo');" ".exit"
```

---

## ⚙️ Servidor de Embeddings

O componente Python roda localmente e responde em:  
```
http://127.0.0.1:5005/embed
```

Ele usa o modelo `all-MiniLM-L6-v2` da Sentence Transformers, responsável por converter texto em vetores numéricos usados pela IA local.

---

## 🚀 Dicas Rápidas  

1. **Verificar se o servidor de embeddings está ativo:**  
   ```bash
   curl http://127.0.0.1:5005/
   ```

2. **Gerar embedding manualmente:**  
   ```bash
   curl -X POST -H "Content-Type: application/json" -d '{"text":"teste"}' http://127.0.0.1:5005/embed
   ```
