# 💬 Automação de Mensagens no WhatsApp

Script em Python que cadastra contatos pelo terminal, envia uma mensagem de teste pelo WhatsApp Web e salva os dados cadastrados em uma planilha Excel.

## ✨ Funcionalidades

- Cadastrar nome, idade e número de telefone de cada contato
- Exibir os contatos cadastrados em formato de tabela no terminal
- Enviar uma mensagem de teste para os números informados
- Fechar a aba do WhatsApp Web após cada envio
- Exibir uma notificação no Windows ao concluir os envios
- Salvar os contatos no arquivo `meu_arquivo.xlsx`

## 🛠️ Tecnologias

- **Python**
- **PyWhatKit** — envio de mensagens pelo WhatsApp Web
- **PyAutoGUI** — controle da aba do navegador
- **Pandas** — organização dos dados e criação da planilha
- **OpenPyXL** — suporte à escrita do arquivo Excel
- **Win10Toast** — notificação no Windows

## ▶️ Como executar

> Este projeto foi feito para uso no **Windows**, com o WhatsApp Web aberto e conectado no navegador.

1. Instale as dependências:

```bash
pip install pywhatkit pyautogui pandas openpyxl win10toast
```

2. Execute o script:

```bash
python automaçao_de_mensagens.py
```

3. Informe nome, idade e telefone de cada contato. Use o número no formato internacional, por exemplo: `+554999999999`.
4. Ao terminar o cadastro, confirme a opção de salvar para iniciar os envios e gerar a planilha.

## 📁 Estrutura do projeto

```text
whatsapp-msgs-to-excel/
├── automaçao_de_mensagens.py   # Script principal
└── README.md
```

## ⚠️ Observações

- O WhatsApp Web precisa estar aberto e conectado antes do envio.
- O script aguarda alguns segundos entre os envios para dar tempo de o WhatsApp Web processar cada mensagem.
- Use a automação apenas com contatos que autorizaram receber mensagens e respeite as regras do WhatsApp.

## 📌 Status

Projeto de estudo funcional, criado para praticar automação com Python, manipulação de dados e integração com planilhas Excel.
