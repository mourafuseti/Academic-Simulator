# 👋🏻 Leonardo de Moura Fuseti

Estudante de Defesa Cibernetica no Polo Estacio Piumhi MG . Formação tecnica em Tecnico em Redes de Computadores no IFMG Bambui MG , intusiasta na programação gostando muito de Python e evoluindo dia a dia .

### Conecte-se comigo

[![Perfil DIO](https://img.shields.io/badge/-Meu%20Perfil%20na%20DIO-30A3DC?style=for-the-badge)](https://www.dio.me/users/mourafuseti)
[![E-mail](https://img.shields.io/badge/-Email-000?style=for-the-badge&logo=microsoft-outlook&logoColor=E94D5F)](mailto:mourafuseti@gmail.com)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-000?style=for-the-badge&logo=linkedin&logoColor=30A3DC)](https://www.linkedin.com/in/leonardo-moura-fuseti-4052b0359/)
[![Livro](https://img.shields.io/badge/Livro-Python_do_Básico_ao_Avançado-E94D5F?style=for-the-badge&logo=read-the-docs&logoColor=white)](https://github.com/mourafuseti)

### Habilidades

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kali-linux&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-000?style=for-the-badge&logo=html5&logoColor=30A3DC)
![CSS3](https://img.shields.io/badge/CSS3-000?style=for-the-badge&logo=css3&logoColor=E94D5F)
![JavaScript](https://img.shields.io/badge/JavaScript-000?style=for-the-badge&logo=javascript&logoColor=F0DB4F)
![Sass](https://img.shields.io/badge/SASS-000?style=for-the-badge&logo=sass&logoColor=CD6799)
![Bootstrap](https://img.shields.io/badge/bootstrap-000?style=for-the-badge&logo=bootstrap&logoColor=553C7B)
[![Git](https://img.shields.io/badge/Git-000?style=for-the-badge&logo=git&logoColor=E94D5F)](https://git-scm.com/doc)
[![GitHub](https://img.shields.io/badge/GitHub-000?style=for-the-badge&logo=github&logoColor=30A3DC)](https://docs.github.com/)

### 📊 GitHub Stats

<p align="left">
  <img src="https://github-readme-stats-sigma-five.vercel.app/api?username=mourafuseti&show_icons=true&theme=tokyonight&bg_color=000&border_color=30A3DC&title_color=E94D5F&text_color=FFF" alt="GitHub Stats" />
</p>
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
