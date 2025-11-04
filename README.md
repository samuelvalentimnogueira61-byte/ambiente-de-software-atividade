# 🐳 Meu Primeiro Ambiente Docker Compose

Projeto desenvolvido para a disciplina **Ambiente de Software**, com o objetivo de criar um ambiente simples utilizando Docker Compose com duas aplicações containerizadas:

- 🌐 Um site Flask (Python)
- 🐬 Um banco de dados MySQL

---

## 🎯 Objetivo

Demonstrar a criação e execução de um ambiente Docker básico contendo:

- Um container com Flask
- Um container com MySQL
- Comunicação entre eles via rede interna do Docker (bridge)

---

## ▶️ Como Executar

1. Suba os containers com o Docker Compose:
```bash
docker-compose up --build
```
2. Acesse o navegador em:
```
http://localhost:5000
```

Se a aplicação conseguir se comunicar com o banco de dados, exibirá a mensagem de conexão bem-sucedida.

---

📌 Este é um projeto simples para fins educacionais e prática com Docker Compose.
