# Configuring OLT Huawei - Configurando uma OLT Huawei

display ont autofind all



## 1 - First Step - Create vlans (Primeiro passo: Criação das vlans)
**Criação de VLAN de Serviço**: O primeiro passo é criar uma VLAN que será utilizada para os serviços. A criação de uma VLAN em equipamentos Huawei pode ser feita utilizando o comando vlan seguido do número da VLAN e opções como smart para o modo serviço . É possível também associar a VLAN a uma interface específica. A decisão de quantas VLANs criar (uma ou várias por serviço, porta, slot, etc.).

Tipos de Vlan
* mux 
* smart
* standard
* super
* to

## 2. Second Step: Create DBA Profile e Traffic Table  
Configuração de **DBA Profile** e **Traffic Table** (**Alocação Dinâmica de Banda**):
para fazer o controle de banda dentro da OLT ou seja a alocação dinâmica de banda a OLT Huawei usa o DBA profile e o Traffic Table, pode ser usado o mesmo index de dba-profile e traffic table.
> **DBA Profile** (**Upstream**): O **DBA** (**Dynamic Bandwidth Allocation**) profile é crucial para a alocação dinâmica de banda no sentido de upload (upstream). É criado utilizando o comando `dba-profile add` seguido de um ID e um nome. É fundamental definir o tipo de **T-CONT** (**Traffic Container**) a ser utilizado. recomenda o Tipo 3, que oferece uma banda mínima fixa assegurada e uma banda máxima permitida. Isso garante que cada ONU tenha uma banda mínima para transmissão (necessária para o time slot) e possa utilizar a banda disponível na porta PON até um limite máximo. No exemplo, foi criado um DBA profile com ID 10, nome "BANDWITH-1GB-UPLOAD", com T-CONT tipo 3, banda mínima assegurada de 7168 kbit/s (aproximadamente 7 Mbps) e banda máxima de 1 Giga. Este valor mínimo é calculado com base na distribuição da banda total da porta PON pelo número de ONUs, levando em conta o overhead.

`dba-profile add profile-id 10 profile-name BANDWITH-1GB-UPLOAD type3 assure 7168 max 1000000`
![image](https://github.com/user-attachments/assets/8a0212c2-18d7-46f2-abc4-bb50e6e97518)

show created config **dba-profile**, em pt, mostrar as configurções do **dba-profile** criado:

`display dba-profile profile-id 100`
![image](https://github.com/user-attachments/assets/c9610653-6218-4e07-8194-d1a017dc2a31)

> Traffic Table (Downstream): O Traffic Table é utilizado para a alocação dinâmica de banda no sentido de download (downstream). É configurado com o comando traffic table ip index seguido de um ID. Similar ao DBA profile, define-se uma banda mínima assegurada (CIR), uma banda máxima permitida (PIR) e prioridades. No exemplo, foi criado um Traffic Table com ID 10, banda mínima assegurada de 20 Mbps e banda máxima de 1 Giga, com prioridade. A prioridade também é um fator importante no controle de pacotes. A configuração correta do Traffic Table e do DBA Profile é essencial para evitar filas, latência alta e problemas de desempenho na rede GPON, além de otimizar o uso da CPU da OLT. (O traffic table criado abaixo é do tipo IP).

criar uma tabela de tráfego para limitar a banda downstream:
Comando abaixo utilizado para demonstrar a criação do **traffic table** (donwload), utilizado em produção.

`traffic table ip index 100 cir 20000 pir 1000000 priority 4 priority-policy tag-in-package`
![image](https://github.com/user-attachments/assets/7681ac98-f07e-4e65-a185-d4611cbcaed1)

Comando abaixo utilizado para demonstrar a criação do profile com o CIR e o CBS seu burst e o PIR e o PBS seu burst.

`traffic table ip index 100 cir 10240 cbs 20480 pir 10240 pbs 40960 priority 4 priority policy tag-in-package`

* **cir 10240**: Garante 10 Mbps (10240 kbps) como largura de banda mínima.
* **cbs 20480**: Permite bursts de até 20 MB adicionais dentro do CIR.
* **pir 10240**: Define o pico máximo também como 10 Mbps (neste caso, igual ao CIR, limitando estritamente a banda).
* **pbs 40960**: Permite bursts maiores até 40 MB no pico.
* Se o CIR fosse menor que o PIR (ex.: CIR 5120 kbps e PIR 10240 kbps), o cliente teria 5 Mbps garantidos, mas poderia chegar a 10 Mbps se a rede estivesse ociosa.

No contexto da configuração da OLT Huawei, tanto no DBA Profile (para upload) quanto no Traffic Table (para download). Ao configurar o T-CONT tipo 3 no DBA Profile, ele especifica uma banda mínima fixa que a ONU sempre terá disponível para transmissão. Da mesma forma, no Traffic Table, define-se uma banda mínima assegurada para o fluxo de download.
> CIR - significa (Committed Information Rate, em pt, Taxa de Informação Garantida). Portanto, em resumo, CIR representa a quantidade mínima de banda que é garantida para cada ONU, tanto no sentido de upload quanto de download, assegurando um nível básico de serviço e evitando a degradação da rede em situações de alta demanda. Essa banda mínima assegurada (CIR) é crucial porque, a OLT distribui a banda e não a compartilha. Garantir uma banda mínima para cada ONU é essencial para que ela tenha o time slot necessário para transmitir e receber dados, evitando problemas como filas, latência alta e perda de pacotes.
> No Contexto GPON
> * Upstream: O CIR é configurado no perfil DBA (ex.: dba-profile add ... type3 assure 1024 max 10240), onde "assure" é similar ao CIR (banda garantida) e "max" é similar ao PIR.
> * Downstream: O CIR é aplicado via traffic table associada ao service-port, controlando o tráfego da OLT para a ONT.

Ao configurar uma Traffic Table em uma OLT Huawei, como a MA5800-X7, o parâmetro de prioridade (muitas vezes chamado de "priority" ou associado a filas de QoS) define como o tráfego será tratado em termos de precedência em situações de congestionamento. O apresentador mencionou que os valores variam de 1 a 7, o que corresponde às filas de prioridade disponíveis no sistema de QoS da Huawei. Esses valores indicam níveis de prioridade relativa, mas a interpretação exata depende do contexto de scheduling (agendamento) configurado na OLT.

## Diferença entre os Valores de 1 a 7
Na arquitetura QoS da Huawei, as prioridades são mapeadas para filas de tráfego, e o comportamento dessas filas depende do algoritmo de agendamento configurado (como Strict Priority - SP, Weighted Round Robin - WRR, ou uma combinação). Aqui está a explicação geral:
### Escala de Prioridade:
* 1: Menor prioridade.
* 7: Maior prioridade.
* Os valores intermediários (2, 3, 4, 5, 6) representam níveis crescentes de prioridade, do mais baixo para o mais alto.
### Comportamento no Agendamento:
* Strict Priority (SP): Se o modo de agendamento for SP (prioridade estrita), o tráfego na fila de maior prioridade (7) será sempre processado primeiro até que não haja mais pacotes nessa fila. Só então a fila 6 será atendida, seguida da 5, e assim por diante, até a fila 1. Isso significa que filas de baixa prioridade podem sofrer "starvation" (fome de recursos) se as de alta prioridade estiverem sempre cheias.
* Weighted Round Robin (WRR): Se o modo for WRR, cada fila recebe uma "fatias" de banda proporcional a um peso configurado, mas as filas de maior prioridade ainda tendem a ter preferência relativa. Nesse caso, o valor de 1 a 7 pode influenciar o peso atribuído.
### Aplicação Prática:
* Prioridade 7: Usada para tráfego crítico, como VoIP (voz sobre IP) ou vídeo em tempo real, que exige baixa latência e jitter mínimo.
* Prioridade 4-6: Tráfego importante, mas menos sensível, como streaming de vídeo ou jogos online.
* Prioridade 1-3: Tráfego de baixa prioridade, como downloads em segundo plano, e-mails ou navegação web comum.

### Configuração na Traffic Table
Ao criar uma tabela de tráfego, o parâmetro de prioridade pode ser especificado para classificar o tráfego. Um exemplo básico:

`traffic table ip index 10 cir 10240 cbs 20480 pir 20480 pbs 40960 priority 7`

> Aqui, o tráfego associado a essa tabela (índice 100) terá prioridade máxima (7).

Você também pode associar isso a uma porta de serviço:

`service-port 1 vlan 100 gpon 0/1/0 ont 0 gemport 1 inbound traffic-table index 10 outbound traffic-table index 10`

> O tráfego desse cliente será tratado com prioridade 7.

### Diferenças Práticas entre 1 e 7
* Latência e Jitter: Tráfego com prioridade 7 terá latência e jitter menores em redes congestionadas, enquanto prioridade 1 pode sofrer atrasos significativos.
* Garantia de Entrega: Prioridade 7 tem maior chance de entrega em tempo hábil; prioridade 1 pode ter pacotes descartados primeiro se houver sobrecarga.
* Uso Típico:
*  * 7: Serviços premium ou críticos (ex.: chamadas VoIP de emergência).
*  * 1: Tráfego "best effort" (ex.: torrent ou atualizações de software).

### Contexto na OLT Huawei
Na MA5800-X7, as filas de prioridade (1 a 7) são implementadas no hardware das portas GPON e nas placas de controle. A OLT usa até 8 filas por padrão (0 a 7), mas o apresentador mencionou 1 a 7, possivelmente porque:
* A fila 0 é reservada para tráfego interno (controle da OLT) ou não é configurável diretamente na Traffic Table.
* O intervalo 1-7 é o padrão ajustável para serviços de clientes.
* Resumo
* 1: Menor prioridade, tráfego tratado por último ou com menos recursos.
* 7: Maior prioridade, tráfego tratado primeiro ou com mais recursos.
* A diferença está na ordem de atendimento e na garantia de banda/latência, dependendo do modo de QoS (SP ou WRR).

## 3. Third Step: Create Services Profiles  
Criação de Service Profile: O Service Profile define os serviços que serão entregues nas ONUs, como internet e telefonia (FXS). É criado com o comando ont service-profile gpon profile-id seguido de um ID e um nome. Dentro do Service Profile, configura-se o modo de adaptação das portas (ethernet e POTS), geralmente utilizando um modelo adaptativo para flexibilidade. Também é possível adicionar VLANs específicas a essas interfaces dentro do profile . No exemplo, foi criado um Service Profile com ID 100, nome "P-1Gigabit", com adaptação para portas POTS (adaptativo) e internet (adaptativo até 8 interfaces). Uma VLAN de serviço (no exemplo, 3112) é associada à interface Ethernet 1 para a entrega do serviço de internet9 .

O ont-srvprofile (perfil de serviço da ONT) é um componente essencial na configuração de uma OLT Huawei, como a MA5800-X7, em redes GPON. Ele define os serviços e as configurações que serão aplicados a uma ONT (Optical Network Terminal), ou seja, o equipamento no lado do cliente residencial. Esse perfil é usado para especificar como a ONT vai entregar serviços como internet, IPTV, VoIP ou outros, mapeando portas físicas (ex.: Ethernet, Wi-Fi) e VLANs associadas a esses serviços.
Vou te explicar o que é, para que serve e como funciona no contexto de uma OLT Huawei.

### O que é o ont-srvprofile?
O ont-srvprofile é um perfil configurável na OLT que determina:
* Quantas portas da ONT estarão ativas (ex.: portas Ethernet, POTS para telefonia, etc.).
* Serviços associados a cada porta (ex.: VLANs para internet, IPTV, etc.).
* Comportamento da ONT, como mapeamento de VLANs ou modo de operação (bridge ou roteado).

Ele é aplicado a uma ONT específica durante o provisionamento, junto com o ont-lineprofile (perfil de linha, que configura a conexão física entre OLT e ONT). Enquanto o line profile foca no tráfego entre OLT e ONT (como GEM ports e T-CONTs), o service profile foca no lado do cliente (como as portas da ONT entregam os serviços).

### Para que serve?
* Personalização por cliente: Permite que a OLT configure diferentes serviços para diferentes ONTs (ex.: um cliente com apenas internet, outro com internet + IPTV).
* Gestão de VLANs: Define como as VLANs da rede são mapeadas para as portas da ONT, garantindo que o tráfego chegue ao destino correto.
* Flexibilidade: Facilita a padronização de serviços (ex.: um perfil para clientes residenciais, outro para empresariais).

Por exemplo, em uma rede residencial, o ont-srvprofile pode ativar a porta Ethernet 1 da ONT e associá-la à VLAN 100 para internet.

### Como funciona na prática?
Na OLT Huawei, o processo envolve:
1. Criar o perfil de serviço com o comando ont-srvprofile gpon.
2. Configurar as portas da ONT e os serviços associados (ex.: VLANs).
3. Associar o perfil a uma ONT específica durante o provisionamento.
Aqui está um exemplo básico para um cliente residencial com internet:

### Exemplo de Configuração:
> `ont-srvprofile gpon profile-id 10 profile-name "SRV_RESIDENCIAL"`\
> `ont-port eth 1           # Ativa a porta Ethernet 1 da ONT`\
> `port vlan eth 1 100      # Associa a VLAN 100 (internet) à porta Ethernet 1`\
> `commit                   # Confirma as alterações no perfil`\
> `quit                     # Sai do modo de configuração do perfil`

Depois de criado, esse perfil é vinculado a uma ONT:

> `interface gpon 0/1`\
> `ont add 0 sn-auth "48575443ABCDEF12" omci ont-lineprofile-id 10 ont-srvprofile-id 10 desc "Cliente_01"`\
> `quit`

### Componentes Principais do ont-srvprofile
1. ont-port:
* Define quais portas da ONT estarão ativas.
* Exemplo: ont-port eth 1 ativa a porta Ethernet 1; ont-port pots 1 ativa a porta de telefonia (POTS).
* Depende do modelo da ONT (ex.: Huawei HG8245H tem 4 portas Ethernet e 2 POTS).
2. port vlan:
* Associa uma VLAN a uma porta específica da ONT.
* Exemplo: port vlan eth 1 100 significa que a porta Ethernet 1 entrega tráfego da VLAN 100.
* Pode operar em modo "tagged" (com tag VLAN) ou "untagged" (sem tag, comum para clientes residenciais).
3. Outras Configurações (Opcionais):
* Multicast: Para IPTV (ex.: multicast mode igmp-snooping).
* QoS: Prioridade de tráfego nas portas.
* Portas Wi-Fi: Configuração de SSIDs (se a ONT suportar).

### Exemplo com Múltiplos Serviços
Suponha que o cliente tenha internet (VLAN 100) e IPTV (VLAN 200):

> `ont-srvprofile gpon profile-id 20 profile-name "SRV_INTERNET_IPTV"`\
> `ont-port eth 1           # Porta 1 para internet`\
> `ont-port eth 2           # Porta 2 para IPTV`\
> `port vlan eth 1 100      # VLAN 100 na porta 1`\
> `port vlan eth 2 200      # VLAN 200 na porta 2`\
> `commit`\
> `quit`

Nesse caso:
* A porta Ethernet 1 da ONT entrega internet.
* A porta Ethernet 2 entrega IPTV.
### Diferença entre ont-srvprofile e ont-lineprofile
* ont-lineprofile: Configura o "caminho" entre a OLT e a ONT (T-CONTs, GEM ports, largura de banda upstream).
* ont-srvprofile: Configura o "resultado" na ONT (portas físicas, serviços entregues ao cliente).

Por exemplo:
* O ont-lineprofile mapeia a VLAN 100 para um GEM port.
* O ont-srvprofile diz que essa VLAN 100 sai pela porta Ethernet 1.

Verificação
Após aplicar o perfil, você pode verificar:

display ont info 0/1/0 0

Veja se o ont-srvprofile-id está correto e se a ONT está "online".


display ont port vlan 0/1/0 0 eth 1

Confirme as VLANs associadas às portas da ONT.
Resumo
O ont-srvprofile é o perfil que define como a ONT vai funcionar para o cliente final: quais portas usa, quais serviços entrega e como lida com VLANs. É uma peça-chave para provisionar serviços residenciais de forma eficiente e padronizada. Se precisar de um exemplo mais específico (ex.: com IPTV ou VoIP) ou ajuda para criar um perfil, é só me dizer! Entendeu bem o conceito? Como posso te ajudar mais com isso?

---------------------------
 ont-lineprofile gpon profile-id 727 profile-name "LINE-VLAN727"
  tcont 5 dba-profile-id 10
  tcont 6 dba-profile-id 11
  gem add 5 eth tcont 5
  gem add 6 eth tcont 6
  gem mapping 5 0 vlan 727  
  gem mapping 6 0 vlan 123
  commit
  quit


snmp-agent local-engineid 000007DB034857023999FC3C
 snmp-agent community read hwi_olt1
 snmp-agent community write hwi_olt2
 snmp-agent community read hwi_olt2
 snmp-agent community read hwi_olt2
 snmp-agent community write %#%#t|c,V;(NqVhbS+W*dOW):N{>3v|t/)!\ddJ4YA@Ftl"rD)P*%2nnW70Ths:Y%#%# 
 snmp-agent sys-info version v2c



