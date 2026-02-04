
# 🔒 Ransomware Academic Simulator (2026)

Este projeto é um simulador de Ransomware desenvolvido para fins estritamente acadêmicos como parte integrante do Trabalho de Conclusão de Curso Defesa Cibernetica. O objetivo é demonstrar o funcionamento de ameaças digitais modernas, focando em mecanismos de persistência, exfiltração de dados (C2) e engenharia social.

> **⚠️ AVISO DE SEGURANÇA:** Este software não realiza criptografia real de arquivos. Ele simula visualmente o processo e utiliza técnicas de bloqueio de sistema para fins demonstrativos. Nunca utilize este código para fins maliciosos.

---

## 🚀 Funcionalidades Demonstradas

O simulador implementa as seguintes técnicas utilizadas por grupos de Ransomware reais:

- **Interface Visual de Pressão Psicológica:** Tela cheia persistente com temporizador regressivo e barra de progresso.
- **Low-Level Keyboard Hooking:** Bloqueio de teclas de sistema (Win, Alt+Tab, Alt+F4, Esc) para impedir a evasão da vítima.
- **Mecanismo de Persistência:** Inserção automática no Registro do Windows (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`) para reinicialização junto com o sistema.
- **C2 (Command & Control):** Integração com API do Telegram para envio de dados da vítima (IP Local, IP Externo, Geolocalização e Informações do SO).
- **Auto-Cleanup:** Remoção automática da persistência após a inserção da chave de descriptografia correta.

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Python 3.14+
- **Interface Gráfica:** Tkinter
- **Monitoramento de Hardware:** Pynput (Keyboard Listener)
- **Rede:** Requests (Comunicação C2 e Geolocation)
- **Segurança de Execução:** Threading (Processamento paralelo de tarefas)
- **Compilação:** PyInstaller (Criação de executável standalone com privilégios UAC)

---

## 📦 Como Instalar e Rodar

### 1. Pré-requisitos
Certifique-se de ter o Python instalado e um ambiente virtual configurado.

```bash
# Instalação das dependências
pip install requests qrcode[pil] Pillow pynput

```

### 2. Configuração

No arquivo `main.py`, configure suas credenciais do Telegram:

```python
TOKEN_BOT = "SEU_TOKEN_AQUI"
CHAT_ID = "SEU_CHAT_ID_AQUI"

```

### 3. Gerando o Executável (.exe)

Para testar a persistência e o bloqueio de teclas, gere o executável com privilégios
de administrador:

```bash
pyinstaller --onefile --noconsole --uac-admin --name="Seguranca_Sistema_Update" main.py

```

---

## 📊 Arquitetura do Sistema

1. **Vetor de Execução:** O arquivo solicita permissões de Administrador (UAC).
2. **Setup:** O sistema inicia os hooks de teclado e registra a persistência no Regedit.
3. **Exfiltração:** Coleta dados de rede e envia para o bot do Telegram.
4. **Bloqueio:** A interface assume o controle total da tela (Topmost Fullscreen).

---

## 🏁 Conclusão Acadêmica

A pesquisa demonstra que a eficácia de um ransomware não reside apenas na criptografia, mas 
na capacidade de se manter resiliente no sistema host e na utilização de APIs legítimas
(como o Telegram) para evitar detecção por firewalls tradicionais.

---

**Desenvolvido por:** Leonardo de moura fuseti

**Instituição:** Defesa Cibernetica

**Ano:** 2026

```

---

### Dica para o TCC:
O professor vai adorar ver o **Diagrama de Fluxo** no seu README. Ele explica visualmente o que o
código faz linha por linha.





```
