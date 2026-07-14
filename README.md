Markdown
# 🏢 Projeto Prático: Arquitetura de Rede Corporativa

Projeto prático desenvolvido para simular a infraestrutura de rede de uma empresa real utilizando o **Cisco Packet Tracer**. O objetivo principal foi aplicar o conceito de **Defesa em Profundidade** (Defense in Depth), garantindo que a segurança física e lógica estivesse presente desde as portas de acesso dos switches até a borda com o provedor de internet (ISP).

## 🚀 Tecnologias e Conceitos 

* **Segmentação Lógica (VLANs L2/L3):** Divisão dos setores de Administração (VLAN 10), TI (VLAN 20) e Servidores (VLAN 30).
* **Segurança de Camada 2 (Port Security):** Proteção contra invasões físicas nos switches utilizando o modo *Sticky MAC* e ações de bloqueio dinâmico (*err-disabled*).
* **Roteamento Inter-VLAN:** Configurado em um Switch Layer 3 (Core) usando SVIs para alto desempenho de tráfego interno.
* **DHCP Relay & DNS:** Implementação do comando `ip helper-address` para delegar IPs dinâmicos de forma centralizada e resolução de nomes internos (`empresa.local`).
* **Segurança de Borda (ACLs Estendidas):** Regras de filtragem granulares para permitir apenas tráfego seguro (HTTP/HTTPS, DNS e DHCP) em direção à rede de servidores, isolando-a de tentativas de ping e varreduras de portas.
* **NAT / PAT Overload:** Mascaramento automático dos IPs privados internos no Router de borda para saída segura à Internet pública.
* **Gerenciamento Seguro:** Bloqueio de portas de gerência vulneráveis (Telnet) e ativação obrigatória de **SSHv2** para controle administrativo via console remota apenas a partir do setor de TI.

---

## 🖼️ Topologia da Rede
![Topologia do Projeto](./topologia.png)

---

## 🛠️ Credenciais de Gerenciamento (SSH)
Para fins de auditoria e testes do laboratório:
* **Switch Core (SW-Core):** Usuário `admin` | Senha `Cisco@123`
* **Roteador de Borda (Router 3):** Usuário `admin` | Senha `SenhaForteSegura123`

---

## 🎓 Autor
* **Pedro Luiz Cavalcante**
* *Universidade Presbiteriana Mackenzie • Ciência da Computação*