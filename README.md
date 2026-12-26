# Rede do EspaçoHub

Rede de um coworking fictício, montada no Cisco Packet Tracer. São 5 setores com 10 aparelhos cada, ligados por cabo e Wi-Fi.

Projeto em dupla da disciplina de Redes de Computadores, do curso de Análise e Desenvolvimento de Sistemas do IFSP, em 2026.

![Desenho geral da rede](imagens/rede-geral.png)

## Como a rede funciona

Um switch central liga o roteador, o servidor e os switches dos 5 setores: Recepção, Salas Privativas, Área Aberta, Administração e TI. Se o switch de um setor parar, os outros continuam funcionando.

O servidor entrega os IPs por DHCP. Em um coworking chega gente com notebook o tempo todo, então configurar cada máquina na mão não faria sentido.

![Configuração do DHCP no servidor](imagens/dhcp.png)

| Equipamento | Modelo | Quantidade |
|---|---|---|
| Roteador | Cisco 2911 | 1 |
| Switch | Cisco 2960 | 6 |
| Servidor DHCP | Server-PT | 1 |
| Access Point | AccessPoint-PT | 1 |
| Computador | PC-PT | 30 |
| Notebook | Laptop-PT | 10 |
| Impressora | Printer-PT | 5 |
| Telefone IP | Cisco 7960 | 5 |

## Endereços

Rede `192.168.10.0/24`

| O quê | IP | Como recebe |
|---|---|---|
| Roteador (gateway) | `192.168.10.1` | Fixo |
| Servidor | `192.168.10.2` | Fixo |
| Aparelhos dos setores | `192.168.10.100` a `192.168.10.249` | DHCP |

## Testes

Ping para o roteador e para outra máquina da rede, com 0% de perda nos dois:

![Resultado do ping](imagens/ping.png)

Os 2 notebooks da Área Aberta se conectam pelo Wi-Fi e também recebem IP do servidor:

![Área Aberta com o Access Point](imagens/area-aberta.png)

## O que ainda falta

- [ ] Separar os setores com VLANs. Hoje quem entra no Wi-Fi está na mesma rede da Administração
- [ ] Colocar senha no Wi-Fi, que está aberto
- [ ] Configurar os telefones IP, que estão ligados mas ainda não têm ramal

## Como abrir

Baixe o `espacohub.pkt` e abra no Cisco Packet Tracer 9.0 ou mais novo.

## Minha parte

O trabalho foi em dupla. Eu montei a rede no Packet Tracer, configurei os equipamentos e fiz os testes. O planejamento foi feito pelos dois.

Nara dos Santos Pereira
