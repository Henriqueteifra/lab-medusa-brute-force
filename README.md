# lab-medusa-brute-force
# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para demonstrar cenários de ataque de força bruta e *password spraying* em ambiente controlado, utilizando **Kali Linux**, **Medusa**, **Metasploitable 2** e **DVWA**, com foco em validação de acessos e medidas de prevenção.

> **Aviso Ético:** Todos os testes foram executados exclusivamente em laboratório local isolado (rede *Host-Only* no VirtualBox). As técnicas aqui documentadas têm fins estritamente educacionais e de defesa cibernética.

---

## Topologia do Ambiente

| Máquina Virtual | Sistema Operacional | IP (Rede Host-Only) | Função |
| :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | `192.168.56.101` | Reconhecimento e execução dos ataques |
| **Alvo** | Metasploitable 2 | `192.168.56.102` | Serviços vulneráveis (FTP, DVWA, SMB) |

* **Configuração de Rede:** Adaptador *Host-Only* (`vboxnet0`) no VirtualBox, garantindo isolamento total da rede externa.

---

## Ferramentas Utilizadas
* **VirtualBox** (virtualização e rede interna)
* **Nmap** (enumeração de portas e serviços)
* **Medusa** (ataques de força bruta e *password spraying*)
* **enum4linux** (enumeração de usuários SMB)
* **ftp / smbclient** (validação manual de credenciais)

---

## 1. Reconhecimento e Wordlists

Varredura inicial dos serviços alvo:
```bash
nmap -sV -p 21,80,139,445 192.168.56.102
