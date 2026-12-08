# Pod Networking Fundamentals
The network boundary in Kubernetes is the pod, not the container. Every container in a pod sits inside the same network namespace, so from the network’s point of view, the pod behaves as a single network endpoint with one IP address.

The ip netns command family works with network namespaces that are exposed as named entries on a Linux system. In environments where the container runtime makes pod namespaces available this way, you can list them with:

```bash
kubectl config current-context
aks-lf-admin

# creo un pod de troubleshooting
kubectl create namespace network-lab

kubectl run netshoot \
  --image=nicolaka/netshoot \
  --namespace=network-lab \
  --restart=Never \
  --command -- sleep infinity

kubectl exec -it netshoot -n network-lab -- bash


# veo el namespace dentro del pod
readlink /proc/self/ns/net
net:[4026532473]

# para ver los namespaces desde un ndo
# veo en que nodo está mi pod
kubectl get pods -n network-lab -o wide
NAME       READY   STATUS    RESTARTS   AGE     IP             NODE                                NOMINATED NODE   READINESS GATES
netshoot   1/1     Running   0          5m49s   10.244.0.105   aks-agentpool-36530001-vmss000000   <none>           <none>

# me logeo en el nodo
 kubectl debug node/aks-agentpool-36530001-vmss000000 -it --image=nicolaka/netshoot --profile=sysadmin

# me hago root
chroot /host

# miro los namespaces
ip netns list
cni-d6c31147-b3f5-f2fc-2834-e68c950bbbaa (id: 0)
cni-6c23e8aa-0c79-e15b-0c38-a66d3d55eea3 (id: 5)
cni-c399cc82-98d9-332e-ea32-dc54e386bf61 (id: 8)
cni-f5cf0e8e-c64e-970d-bfbf-d8719438ec11 (id: 7)
cni-6a55beaa-20eb-f7d7-8ed3-3d27f3ce8cd6 (id: 6)
cni-2390b472-59a8-8032-94d9-022d08c4c033 (id: 1)
cni-4972ea69-fce9-6198-9521-deedf7b158bc (id: 3)
cni-b34c91a7-b503-2fca-30b7-5a1b99dad955 (id: 2)
```

A pod’s network namespace provides isolation, but traffic still needs a connection between the pod and the host.

A pod in its own namespace is isolated, which is what you want for separation, but on its own it cannot reach anything. Isolation and connectivity pull in opposite directions, and the pod network has to deliver both. 

The device that resolves this is the virtual Ethernet pair. In bridge-based networks, a bridge then lets many pods on one node reach each other.

The Veth Pair as a Virtual Cable

A veth pair, or virtual Ethernet pair, is a Linux device type that is always created as two connected interfaces. Any packet transmitted on one end is immediately received on the other, so a veth pair behaves like a short virtual cable with a plug at each end. 

The reason it matters for pods is that the two ends can sit in different network namespaces. You place one end inside the pod's namespace and leave the other end in the host namespace. The two namespaces can then pass packets to each other even though they are otherwise isolated.

![alt text](img/podHostNet.png)

El virtual ethernet en el pod se llama eth0 y en el nodo veth....

Se puede ver la relación entre los dos endpoints
```bash
# en el pod
ip link show type veth
25: eth0@if26: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether ba:09:f4:28:53:41 brd ff:ff:ff:ff:ff:ff link-netnsid 0

# 25 es el ifindex en el pod
# eth0@26
    # eth0 es el nombre de la interfaz de red
    # 26 es el iflink del otro extremo, del nodo

# en el nodo n
ip link show type veth
6: azva54bc156b83@if5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether aa:aa:aa:aa:aa:aa brd ff:ff:ff:ff:ff:ff link-netns cni-2390b472-59a8-8032-94d9-022d08c4c033
8: azv8777ab6dc23@if7: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether aa:aa:aa:aa:aa:aa brd ff:ff:ff:ff:ff:ff link-netns cni-4972ea69-fce9-6198-9521-deedf7b158bc
12: azve21e0ed34e9@if11: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether aa:aa:aa:aa:aa:aa brd ff:ff:ff:ff:ff:ff link-netns cni-b34c91a7-b503-2fca-30b7-5a1b99dad955
16: azvb07b2609062@if15: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether aa:aa:aa:aa:aa:aa brd ff:ff:ff:ff:ff:ff link-netns cni-6c23e8aa-0c79-e15b-0c38-a66d3d55eea3
18: azv6df04464e84@if17: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether aa:aa:aa:aa:aa:aa brd ff:ff:ff:ff:ff:ff link-netns cni-6a55beaa-20eb-f7d7-8ed3-3d27f3ce8cd6
20: azv002bb5eb8fa@if19: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether aa:aa:aa:aa:aa:aa brd ff:ff:ff:ff:ff:ff link-netns cni-c399cc82-98d9-332e-ea32-dc54e386bf61
22: azvee12f154d19@if21: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether aa:aa:aa:aa:aa:aa brd ff:ff:ff:ff:ff:ff link-netns cni-f5cf0e8e-c64e-970d-bfbf-d8719438ec11
26: azvf97f9dac133@if25: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether aa:aa:aa:aa:aa:aa brd ff:ff:ff:ff:ff:ff link-netns cni-d6c31147-b3f5-f2fc-2834-e68c950bbbaa

# 26 es el nombre del ifindex del nodo
# azvf97f9dac133@if25:
    # azvf97f9dac133 es el nombre de la interfaz de red
    # if25 es el iflink del otro extremo, del pod
```

# Connecting Pods on One Node
Each pod still has its own network namespace and veth pair, but those individual connections must be brought together before pods on the same node can exchange traffic. In a bridge-based network, a Linux bridge provides that shared connection

A bridge is a software network switch built into the kernel. Interfaces attached to it can forward frames to each other as if they were plugged into the same physical switch. 

Many bridge-based CNI plugins create one bridge on the node, often named cni0, and attach the host-side end of every pod’s veth pair to it. In this layout, the bridge is commonly assigned the gateway IP address for the node’s pod subnet, allowing it to act as the default gateway for the attached pods.

![alt text](img/bridgeNode.png)


Tracing Pod-to-Pod Traffic on the Same Node
creo 2 pods en el mismo node
```bash
kubectl run netshoot1 \
  --image=nicolaka/netshoot \
  --namespace=network-lab \
  --restart=Never \
  --command -- sleep infinity

kubectl run netshoot2 \
  --image=nicolaka/netshoot \
  --namespace=network-lab \
  --restart=Never \
  --command -- sleep infinity

# miro que están en el mismo nodo
kubectl get pods --namespace network-lab -o wide
NAME        READY   STATUS    RESTARTS   AGE     IP             NODE                                NOMINATED NODE   READINESS GATES
netshoot1   1/1     Running   0          3h44m   10.244.1.221   aks-agentpool-36530001-vmss000001   <none>           <none>
netshoot2   1/1     Running   0          3h44m   10.244.1.215   aks-agentpool-36530001-vmss000001   <none>           <none>

```

Sigo el paquete
![alt text](img/packetPod2Pod.png)

```bash
# identifico las veth
kubectl exec -n network-lab netshoot1 -- ip link show type veth
17: eth0@if18: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether 06:4f:b1:da:fc:e8 brd ff:ff:ff:ff:ff:ff link-netnsid 0

kubectl exec -n network-lab netshoot2 -- ip link show type veth
19: eth0@if20: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether 02:07:1b:b6:0b:dd brd ff:ff:ff:ff:ff:ff link-netnsid 00

# veo el routing de cada pod. En este caso los 2 pods tienen el mismo gateway de salida 169.254.1.1
kubectl exec -n network-lab netshoot1 -- ip route
default via 169.254.1.1 dev eth0 proto static
169.254.1.1 dev eth0 proto static scope link

kubectl exec -n network-lab netshoot2 -- ip route
default via 169.254.1.1 dev eth0 proto static
169.254.1.1 dev eth0 proto static scope link

# miro la ruta de un pod a otro, como esperabamos la ruta va por el gateway por defecto
kubectl exec -n network-lab netshoot1 -- ip route get 10.244.1.215
10.244.1.215 via 169.254.1.1 dev eth0 src 10.244.1.221 uid 0
    cache

kubectl exec -n network-lab netshoot2 -- ip route get 10.244.1.221
10.244.1.221 via 169.254.1.1 dev eth0 src 10.244.1.215 uid 0


# genero trafico de un pod a otro para ver la tabla de vecinos luego
kubectl exec -n network-lab netshoot1 -- ping -c 3 10.244.1.215

# veo la tabla de vecinos
# veo que el pod1 y el pod2 tienen la mac del gateway 169.254.1.1
kubectl exec -n network-lab netshoot1 -- ip neigh
10.224.0.4 dev eth0 lladdr aa:aa:aa:aa:aa:aa STALE
169.254.1.1 dev eth0 lladdr aa:aa:aa:aa:aa:aa REACHABLE

kubectl exec -n network-lab netshoot2 -- ip neigh
10.224.0.4 dev eth0 lladdr aa:aa:aa:aa:aa:aa STALE
169.254.1.1 dev eth0 lladdr aa:aa:aa:aa:aa:aa REACHABLE

# El nodo dispone de un extremo de cada pareja veth.
# La interfaz del nodo con ifindex 18 está conectada a eth0
# del pod netshoot1, cuyo ifindex es 17.
#
# La interfaz del nodo con ifindex 20 está conectada a eth0
# del pod netshoot2, cuyo ifindex es 19.
ip link show type veth
18: azv8fa66ea71cc@if17: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether aa:aa:aa:aa:aa:aa brd ff:ff:ff:ff:ff:ff link-netns cni-ac53ab4d-6ab6-f8e3-fd24-4f40c26c9ab1
20: azvdda2e930f49@if19: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether aa:aa:aa:aa:aa:aa brd ff:ff:ff:ff:ff:ff link-netns cni-8ffb67c7-ab11-c432-781b-f3748c12159a

# Consulto la tabla de vecinos del nodo.
#
# Para netshoot1 (10.244.1.221), el nodo conoce su MAC
# 06:4f:b1:da:fc:e8 a través de azv8fa66ea71cc.
#
# Para netshoot2 (10.244.1.215), el nodo conoce su MAC
# 02:07:1b:b6:0b:dd a través de azvdda2e930f49.
#
# STALE indica que la asociación IP-MAC sigue siendo válida,
# pero no se ha confirmado recientemente la alcanzabilidad
# del vecino.

ip neigh
ip neigh
10.244.1.189 dev azv73c7799c719 lladdr c6:67:55:88:bd:5c REACHABLE
10.244.1.180 dev azvb4d79660e87 lladdr 26:2f:e8:94:db:7d REACHABLE
10.244.1.215 dev azvdda2e930f49 lladdr 02:07:1b:b6:0b:dd STALE
10.244.1.95 dev azvd38f801e26c lladdr 42:07:50:88:62:15 REACHABLE
10.224.0.5 dev eth0 lladdr 12:34:56:78:9a:bc REACHABLE
10.244.1.221 dev azv8fa66ea71cc lladdr 06:4f:b1:da:fc:e8 STALE
10.224.0.1 dev eth0 lladdr 12:34:56:78:9a:bc REACHABLE
10.244.1.173 dev azvc41628ba0f9 lladdr 46:3d:a9:0d:95:40 REACHABLE

# miro los bridge (dependiendo del aks puede que no use bridge sino ip routing)
# en micaso no se ve ningún bridge
ip link show type bridge
bridge link show


# Consulto la tabla de routing del nodo.
#
# El nodo dispone de rutas estáticas /32 hacia cada pod.
#
# Para alcanzar netshoot1 (10.244.1.221), el kernel
# selecciona la interfaz azv8fa66ea71cc.
#
# Para alcanzar netshoot2 (10.244.1.215), el kernel
# selecciona la interfaz azvdda2e930f49.
ip route
default via 10.224.0.1 dev eth0 proto dhcp src 10.224.0.4 metric 100
10.224.0.0/16 dev eth0 proto kernel scope link src 10.224.0.4 metric 100
10.224.0.1 dev eth0 proto dhcp scope link src 10.224.0.4 metric 100
10.244.1.95 dev azvd38f801e26c proto static
10.244.1.173 dev azvc41628ba0f9 proto static
10.244.1.180 dev azvb4d79660e87 proto static
10.244.1.189 dev azv73c7799c719 proto static
10.244.1.215 dev azvdda2e930f49 proto static
10.244.1.221 dev azv8fa66ea71cc proto static
168.63.129.16 via 10.224.0.1 dev eth0 proto dhcp src 10.224.0.4 metric 100
169.254.169.254 via 10.224.0.1 dev eth0 proto dhcp src 10.224.0.4 metric 100
```

Ahora sigmos un paquete paso a paso y usaré 5 pantallas

## Pod-to-Pod Communication — Same Node — Packet Capture

### Objetivo

Analizar mediante `tcpdump` cómo se comunican dos pods desplegados en el mismo nodo de Kubernetes y comprobar qué campos de las cabeceras Ethernet e IPv4 se modifican durante el recorrido.

En este laboratorio utilizaremos cinco terminales:

- Cuatro terminales para capturar tráfico.
- Una terminal para generar tráfico ICMP.

### Entorno del laboratorio

| Parámetro | Valor |
| --- | --- |
| Namespace | `network-lab` |
| Nodo | `aks-agentpool-36530001-vmss000001` |
| Node IP | `10.224.0.4` |
| Pod 1 | `netshoot1` |
| Pod 1 IP | `10.244.1.221` |
| Pod 2 | `netshoot2` |
| Pod 2 IP | `10.244.1.215` |
| Default gateway | `169.254.1.1` |
| Gateway MAC | `aa:aa:aa:aa:aa:aa` |

### Interfaces de red

| Ubicación | Interfaz | ifindex | iflink | MAC |
| --- | --- | ---: | ---: | --- |
| Pod 1 | eth0 | 17 | 18 | 06:4f:b1:da:fc:e8 |
| Nodo | azv8fa66ea71cc | 18 | 17 | aa:aa:aa:aa:aa:aa |
| Nodo | azvdda2e930f49 | 20 | 19 | aa:aa:aa:aa:aa:aa |
| Pod 2 | eth0 | 19 | 20 | 02:07:1b:b6:0b:dd |

> Los nombres de las interfaces, sus índices y las direcciones IP pueden cambiar si se recrean los pods. Deben verificarse antes de repetir el laboratorio.

### Topología del laboratorio

```text
+------------------------+     +------------------------+
|       netshoot1        |     |       netshoot2        |
|     10.244.1.221       |     |     10.244.1.215       |
|                        |     |                        |
|    eth0 (ifindex 17)   |     |    eth0 (ifindex 19)   |
|      Terminal 1        |     |      Terminal 4        |
+-----------+------------+     +-----------+------------+
            |                              ^
            | veth pair                    | veth pair
            | 17 <-> 18                    | 20 <-> 19
            |                              |
+-----------+------------------------------+------------+
|           v                              |            |
|   azv8fa66ea71cc                 azvdda2e930f49       |
|     ifindex 18                     ifindex 20         |
|     Terminal 2                     Terminal 3         |
|           |                              ^            |
|           +------ Layer 3 Routing -------+            |
|                                                       |
|               AKS Node: 10.224.0.4                    |
+-------------------------------------------------------+
```

### Terminal 1 — Captura de tráfico en Pod 1

Capturamos el tráfico entrante y saliente de la interfaz `eth0` del pod `netshoot1`.

```bash
kubectl exec -it -n network-lab netshoot1 -- tcpdump -n -e -vv -i eth0 icmp
```

### Terminal 2 — Captura de tráfico en la veth de Pod 1

Accedemos al nodo donde están desplegados los dos pods.

```bash
kubectl debug node/aks-agentpool-36530001-vmss000001 -it --image=nicolaka/netshoot --profile=sysadmin
```

Capturamos el tráfico en la interfaz veth correspondiente al pod `netshoot1`.

```bash
tcpdump -n -e -vv -i azv8fa66ea71cc icmp
```

> No es necesario ejecutar `chroot /host /bin/bash`, ya que el contenedor de depuración comparte el network namespace del nodo y dispone de tcpdump.
>
> Si ejecutamos chroot, tcpdump deberá estar instalado en el sistema operativo del nodo.

### Terminal 3 — Captura de tráfico en la veth de Pod 2

Abrimos otra sesión de depuración en el mismo nodo.

```bash
kubectl debug node/aks-agentpool-36530001-vmss000001 -it --image=nicolaka/netshoot --profile=sysadmin
```

Capturamos el tráfico en la interfaz veth correspondiente al pod `netshoot2`.

```bash
tcpdump -n -e -vv -i azvdda2e930f49 icmp
```

### Terminal 4 — Captura de tráfico en Pod 2

Capturamos el tráfico entrante y saliente de la interfaz `eth0` del pod `netshoot2`.

```bash
kubectl exec -it -n network-lab netshoot2 -- tcpdump -n -e -vv -i eth0 icmp
```

### Terminal 5 — Generación de tráfico ICMP

Una vez iniciadas las cuatro capturas, generamos tres peticiones ICMP desde `netshoot1` hacia `netshoot2`.

```bash
kubectl exec -n network-lab netshoot1 -- ping -c 3 10.244.1.215
```

Una vez terminado el ping, detenemos las cuatro capturas mediante `Ctrl+C`.

### Parámetros de tcpdump

| Parámetro | Descripción |
| --- | --- |
| `-n` | No realiza resolución de nombres de host |
| `-e` | Muestra la cabecera Ethernet, incluyendo las direcciones MAC |
| `-vv` | Aumenta el nivel de detalle, incluyendo el TTL |
| `-i` | Especifica la interfaz de captura |
| `icmp` | Filtra el tráfico ICMP sobre IPv4 |

## Resultados de las capturas

En cada terminal se observan tres peticiones ICMP Echo Request y tres respuestas ICMP Echo Reply.

Para simplificar el análisis, conservamos únicamente la primera petición y su correspondiente respuesta (`seq 1`).

### Terminal 1 — Pod 1

```text
tcpdump: listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes

# ICMP Echo Request

23:25:19.497271 06:4f:b1:da:fc:e8 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 24290, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.221 > 10.244.1.215: ICMP echo request, id 5, seq 1, length 64

# ICMP Echo Reply

23:25:19.497321 aa:aa:aa:aa:aa:aa > 06:4f:b1:da:fc:e8, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 63441, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.1.215 > 10.244.1.221: ICMP echo reply, id 5, seq 1, length 64
```

Observamos que:

- La MAC de origen es la MAC de `netshoot1`.
- La MAC de destino es la MAC asociada al default gateway.
- La IP de origen es `10.244.1.221`.
- La IP de destino es `10.244.1.215`.
- El TTL inicial de la petición es 64.
- El TTL de la respuesta recibida es 63.

El pod utiliza la MAC del gateway, pero mantiene como IP de destino la IP del pod `netshoot2`.

### Terminal 2 — Interfaz veth de Pod 1 en el nodo

```text
tcpdump: listening on azv8fa66ea71cc, link-type EN10MB (Ethernet), snapshot length 262144 bytes

# ICMP Echo Request

23:25:19.497275 06:4f:b1:da:fc:e8 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 24290, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.221 > 10.244.1.215: ICMP echo request, id 5, seq 1, length 64

# ICMP Echo Reply

23:25:19.497320 aa:aa:aa:aa:aa:aa > 06:4f:b1:da:fc:e8, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 63441, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.1.215 > 10.244.1.221: ICMP echo reply, id 5, seq 1, length 64
```

Al comparar las terminales 1 y 2 observamos que:

- Las direcciones MAC permanecen intactas.
- Las direcciones IP permanecen intactas.
- El TTL permanece intacto.
- Los identificadores IPv4 e ICMP permanecen intactos.

La pareja veth transporta la trama Ethernet desde el network namespace del pod hasta el network namespace del nodo sin realizar routing de capa 3.

### Terminal 3 — Interfaz veth de Pod 2 en el nodo

```text
tcpdump: listening on azvdda2e930f49, link-type EN10MB (Ethernet), snapshot length 262144 bytes

# ICMP Echo Request

23:25:19.497304 aa:aa:aa:aa:aa:aa > 02:07:1b:b6:0b:dd, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 24290, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.221 > 10.244.1.215: ICMP echo request, id 5, seq 1, length 64

# ICMP Echo Reply

23:25:19.497316 02:07:1b:b6:0b:dd > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 63441, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.1.215 > 10.244.1.221: ICMP echo reply, id 5, seq 1, length 64
```

Al comparar las terminales 2 y 3 observamos que:

- La MAC de origen cambia a `aa:aa:aa:aa:aa:aa`.
- La MAC de destino cambia a `02:07:1b:b6:0b:dd`.
- Las direcciones IP permanecen intactas.
- El TTL disminuye de 64 a 63.
- Los identificadores IPv4 e ICMP permanecen intactos.

Este comportamiento demuestra que el nodo realiza forwarding de capa 3.

### Terminal 4 — Pod 2

```text
tcpdump: listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes

# ICMP Echo Request

23:25:19.497306 aa:aa:aa:aa:aa:aa > 02:07:1b:b6:0b:dd, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 24290, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.221 > 10.244.1.215: ICMP echo request, id 5, seq 1, length 64

# ICMP Echo Reply

23:25:19.497316 02:07:1b:b6:0b:dd > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 63441, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.1.215 > 10.244.1.221: ICMP echo reply, id 5, seq 1, length 64
```

Al comparar las terminales 3 y 4 observamos que:

- Las direcciones MAC permanecen intactas.
- Las direcciones IP permanecen intactas.
- El TTL permanece intacto.
- Los identificadores IPv4 e ICMP permanecen intactos.

La segunda pareja veth transporta la trama Ethernet desde el network namespace del nodo hasta el network namespace del pod de destino.

El pod `netshoot2` recibe la petición ICMP y genera una nueva respuesta ICMP con TTL inicial 64.

## Análisis de las capturas

### ICMP Echo Request

Recorrido desde `netshoot1` hasta `netshoot2`.

| Terminal | Interfaz | Source MAC | Destination MAC | TTL |
| --- | --- | --- | --- | ---: |
| 1 | eth0 (17) | 06:4f:b1:da:fc:e8 | aa:aa:aa:aa:aa:aa | 64 |
| 2 | veth (18) | 06:4f:b1:da:fc:e8 | aa:aa:aa:aa:aa:aa | 64 |
| 3 | veth (20) | aa:aa:aa:aa:aa:aa | 02:07:1b:b6:0b:dd | 63 |
| 4 | eth0 (19) | aa:aa:aa:aa:aa:aa | 02:07:1b:b6:0b:dd | 63 |

Los siguientes campos permanecen constantes durante todo el recorrido:

```text
Source IP:       10.244.1.221
Destination IP:  10.244.1.215
IPv4 ID:         24290
ICMP ID:         5
ICMP Sequence:   1
```

### ICMP Echo Reply

Recorrido desde `netshoot2` hasta `netshoot1`.

| Terminal | Interfaz | Source MAC | Destination MAC | TTL |
| --- | --- | --- | --- | ---: |
| 4 | eth0 (19) | 02:07:1b:b6:0b:dd | aa:aa:aa:aa:aa:aa | 64 |
| 3 | veth (20) | 02:07:1b:b6:0b:dd | aa:aa:aa:aa:aa:aa | 64 |
| 2 | veth (18) | aa:aa:aa:aa:aa:aa | 06:4f:b1:da:fc:e8 | 63 |
| 1 | eth0 (17) | aa:aa:aa:aa:aa:aa | 06:4f:b1:da:fc:e8 | 63 |

Los siguientes campos permanecen constantes durante todo el recorrido de la respuesta:

```text
Source IP:       10.244.1.215
Destination IP:  10.244.1.221
IPv4 ID:         63441
ICMP ID:         5
ICMP Sequence:   1
```

### Estructura de la trama Ethernet

En las capturas observamos una longitud total de 98 bytes.

```text
+----------------------------------+
| Ethernet Header       14 bytes   |
+----------------------------------+
| IPv4 Header           20 bytes   |
+----------------------------------+
| ICMP Header            8 bytes   |
+----------------------------------+
| ICMP Payload          56 bytes   |
+----------------------------------+
| Total                 98 bytes   |
+----------------------------------+
```

| Componente | Tamaño |
| --- | ---: |
| Ethernet Header | 14 bytes |
| IPv4 Header | 20 bytes |
| ICMP Header | 8 bytes |
| ICMP Payload | 56 bytes |
| ICMP Message | 64 bytes |
| IPv4 Packet | 84 bytes |
| Ethernet Frame capturada | 98 bytes |

La longitud capturada no incluye el Ethernet FCS.

## Relación con las tablas de routing y vecinos

### Routing table del pod de origen

Desde el pod `netshoot1`:

```bash
ip route
```

```text
default via 169.254.1.1 dev eth0 proto static
169.254.1.1 dev eth0 proto static scope link
```

Consultamos la ruta hacia el pod de destino:

```bash
ip route get 10.244.1.215
```

```text
10.244.1.215 via 169.254.1.1 dev eth0 src 10.244.1.221 uid 0
    cache
```

El pod utiliza el default gateway como siguiente salto.

### Neighbor table del pod de origen

```bash
ip neigh
```

```text
169.254.1.1 dev eth0 lladdr aa:aa:aa:aa:aa:aa REACHABLE
```

Esta entrada explica por qué la MAC de destino de la trama Ethernet que sale del pod es `aa:aa:aa:aa:aa:aa`.

La IP de destino sigue siendo la IP del pod `netshoot2`.

### Routing table del nodo

Desde el nodo:

```bash
ip route
```

Extracto de la tabla de routing:

```text
10.244.1.215 dev azvdda2e930f49 proto static
10.244.1.221 dev azv8fa66ea71cc proto static
```

El nodo dispone de rutas individuales /32 hacia los pods locales.

Consultamos la ruta hacia `netshoot2`:

```bash
ip route get 10.244.1.215
```

```text
10.244.1.215 dev azvdda2e930f49 src 10.224.0.4 uid 0
    cache
```

La ruta indica que el tráfico destinado a `netshoot2` debe salir por la interfaz `azvdda2e930f49`.

> El campo `src 10.224.0.4` indica la dirección IP de origen preferida para tráfico generado localmente por el nodo. No significa que se realice SNAT sobre los paquetes reenviados desde los pods.

### Neighbor table del nodo

```bash
ip neigh
```

Extracto de la tabla de vecinos:

```text
10.244.1.215 dev azvdda2e930f49 lladdr 02:07:1b:b6:0b:dd STALE
10.244.1.221 dev azv8fa66ea71cc lladdr 06:4f:b1:da:fc:e8 STALE
```

El nodo dispone de las asociaciones entre las direcciones IP de los pods y sus correspondientes direcciones MAC.

El estado `STALE` indica que la asociación puede utilizarse, aunque su alcanzabilidad no ha sido confirmada recientemente.

## Recorrido completo del paquete

```text
POD 1 - netshoot1
IP: 10.244.1.221
MAC: 06:4f:b1:da:fc:e8

              |
              | Terminal 1 - eth0 (17)
              |
              | Source MAC: 06:4f:b1:da:fc:e8
              | Dest. MAC:  aa:aa:aa:aa:aa:aa
              | TTL: 64
              |
              | veth pair 17 <-> 18
              | Sin modificaciones
              v

+------------------------------------------------+
|                    AKS NODE                    |
|                                                |
| Terminal 2 - azv8fa66ea71cc (18)                |
|                                                |
| Source MAC: 06:4f:b1:da:fc:e8                   |
| Dest. MAC:  aa:aa:aa:aa:aa:aa                   |
| TTL: 64                                        |
|                                                |
|                 Layer 3 Routing                |
|                         |                      |
|                         v                      |
|                                                |
| - Se determina la interfaz de salida.          |
| - Se obtiene la MAC del siguiente destino.     |
| - Se reconstruye la cabecera Ethernet.         |
| - Se decrementa el TTL.                        |
| - Se actualiza el checksum de IPv4.            |
| - Se conservan las direcciones IP.             |
|                                                |
| Terminal 3 - azvdda2e930f49 (20)                |
|                                                |
| Source MAC: aa:aa:aa:aa:aa:aa                   |
| Dest. MAC:  02:07:1b:b6:0b:dd                   |
| TTL: 63                                        |
+------------------------------------------------+

              |
              | veth pair 20 <-> 19
              | Sin modificaciones
              |
              | Terminal 4 - eth0 (19)
              |
              | Source MAC: aa:aa:aa:aa:aa:aa
              | Dest. MAC:  02:07:1b:b6:0b:dd
              | TTL: 63
              v

POD 2 - netshoot2
IP: 10.244.1.215
MAC: 02:07:1b:b6:0b:dd
```

Durante todo el recorrido del ICMP Echo Request:

```text
Source IP:       10.244.1.221
Destination IP:  10.244.1.215
```

Las direcciones IP permanecen constantes.

## Análisis del TTL

TTL significa Time To Live.

Es un campo de la cabecera IPv4 que limita el número de saltos de routing que puede realizar un paquete.

Cada router que reenvía un paquete IPv4 decrementa su TTL, normalmente en una unidad.

Si el TTL se agota, el paquete se descarta y normalmente se genera un mensaje ICMP Time Exceeded.

En nuestro laboratorio observamos:

```text
Terminal 1       Terminal 2       Terminal 3       Terminal 4

  TTL 64  ------>  TTL 64  ------>  TTL 63  ------>  TTL 63
             |                 |                 |
          veth pair         L3 routing        veth pair
```

Las parejas veth no decrementan el TTL porque no realizan routing por sí mismas.

El nodo decrementa el TTL al realizar forwarding de capa 3.

En el tráfico de respuesta ocurre exactamente lo mismo en sentido contrario.

## Análisis temporal

Utilizando los timestamps de las capturas podemos reconstruir el intercambio ICMP correspondiente a la secuencia 1.

| Evento | Timestamp | Tiempo acumulado |
| --- | --- | ---: |
| Request - Terminal 1 | 23:25:19.497271 | 0 us |
| Request - Terminal 2 | 23:25:19.497275 | 4 us |
| Request - Terminal 3 | 23:25:19.497304 | 33 us |
| Request - Terminal 4 | 23:25:19.497306 | 35 us |
| Reply - Terminal 4 | 23:25:19.497316 | 45 us |
| Reply - Terminal 3 | 23:25:19.497316 | 45 us |
| Reply - Terminal 2 | 23:25:19.497320 | 49 us |
| Reply - Terminal 1 | 23:25:19.497321 | 50 us |

Tiempo observado entre la petición y la respuesta:

```text
50 microsegundos = 0.05 milisegundos
```

Estos valores representan diferencias entre los timestamps de captura, no mediciones exactas del tiempo de procesamiento interno del kernel.

## Layer 2 Switching vs. Layer 3 Routing

En el ejemplo del curso se utiliza un Linux bridge (`cni0`) para conectar los pods.

En nuestro entorno AKS no hemos detectado un Linux bridge y hemos observado forwarding de capa 3 entre los pods locales.

### Arquitectura basada en Linux Bridge

```text
+---------+                       +---------+
|  Pod 1  |                       |  Pod 2  |
| TTL 64  |                       | TTL 64  |
+----+----+                       +----+----+
     |                                 ^
     | veth                            | veth
     v                                 |
+----+---------------------------------+----+
|                Linux Bridge               |
|                    cni0                   |
|                                           |
|             Layer 2 Switching             |
|                                           |
|          MAC addresses preserved          |
|               TTL unchanged               |
+-------------------------------------------+
```

### Arquitectura observada en AKS

```text
+---------+                       +---------+
|  Pod 1  |                       |  Pod 2  |
| TTL 64  |                       | TTL 63  |
+----+----+                       +----+----+
     |                                 ^
     | veth                            | veth
     v                                 |
+----+---------------------------------+----+
|                  AKS Node                 |
|                                           |
|              Layer 3 Routing              |
|                                           |
|           MAC addresses modified          |
|           IP addresses preserved          |
|               TTL decreased               |
+-------------------------------------------+
```

### Comparación

| Característica | Linux Bridge (L2 directo) | Nuestro AKS |
| --- | --- | --- |
| Capa OSI | Layer 2 | Layer 3 |
| Decisión de forwarding | Dirección MAC | Dirección IP |
| Tabla utilizada | FDB | Routing table |
| MAC de origen | Se conserva | Se modifica |
| MAC de destino | Se conserva | Se modifica |
| IP de origen | Se conserva | Se conserva |
| IP de destino | Se conserva | Se conserva |
| TTL | No disminuye | Disminuye |
| Linux bridge | Sí | No detectado |
| Rutas individuales /32 | No necesarias para switching directo | Sí |

## Resumen de operaciones de red

| Operación | Modifica MAC | Modifica IP | Decrementa TTL |
| --- | --- | --- | --- |
| veth pair | No | No | No |
| Layer 2 Switching | No | No | No |
| Layer 3 Routing | Normalmente sí | No | Sí |
| Layer 3 Routing con NAT | Normalmente sí | Sí | Sí |

Esta tabla representa el comportamiento convencional de cada operación, sin mecanismos adicionales de modificación de paquetes.

## Conclusiones

Mediante las cuatro capturas simultáneas de tráfico hemos comprobado experimentalmente cómo se comunican dos pods desplegados en el mismo nodo de Kubernetes.

- Cada pod dispone de su propio network namespace.
- Las parejas veth conectan el network namespace del pod con el network namespace del nodo.
- Las parejas veth transportan las tramas Ethernet sin realizar routing por sí mismas.
- El pod de origen utiliza la MAC asociada a su default gateway.
- El nodo dispone de rutas individuales /32 hacia los pods locales.
- La tabla de vecinos contiene las asociaciones entre las direcciones IP y MAC.
- El nodo realiza forwarding de capa 3.
- Las direcciones MAC se modifican durante el forwarding.
- Las direcciones IP permanecen intactas.
- El TTL disminuye de 64 a 63 al atravesar el nodo.
- No se observa SNAT ni DNAT en las capturas de esta comunicación.
- El tráfico de respuesta sigue el mismo comportamiento en sentido contrario.

La conclusión más importante es que dos pods pueden estar desplegados en el mismo nodo y pertenecer al mismo rango de direcciones IP, pero comunicarse mediante routing de capa 3 en lugar de switching directo de capa 2.

La disminución del TTL y la modificación de las direcciones MAC constituyen la evidencia del forwarding de capa 3 observado en nuestro laboratorio.

## Limpieza del laboratorio

Detenemos las capturas mediante `Ctrl+C` y salimos de las sesiones de depuración.

Identificamos los pods de depuración creados:

```bash
kubectl get pods -A | grep node-debugger
```

Eliminamos únicamente los pods de depuración correspondientes a este laboratorio:

```bash
kubectl delete pod <debug-pod-name> -n <namespace>
```

# Understanding the CNI Contract
Before looking at the plugin, it helps to state precisely what the plugin has to deliver. The Kubernetes network model(opens in a new tab) requires that:

    •    Every pod gets its own unique, cluster-wide IP address.
    •    Pods can communicate with all other pods whether they are on the same node or different nodes.
    •    Pods communicate directly without network address translation (NAT).

Kubernetes itself implements almost none of this. The model is implemented by the container runtime on each node, and the most common runtimes carry it out by calling CNI plugins.

The chain of responsibility starts with the kubelet, the Kubernetes agent on each node. The kubelet communicates with the container runtime through the Container Runtime Interface (CRI)(opens in a new tab), and the runtime invokes the CNI plugin.

When a pod is scheduled to a node, the kubelet asks the runtime to set up the pod sandbox. The runtime creates the pod's network namespace, then invokes the CNI plugin to configure networking inside it.

![alt text](img/cni.png)

A CNI plugin is a plain executable, not a long-running daemon. The runtime invokes it once per operation and passes it information through environment variables and a block of JSON configuration on standard input. 

The specification defines a small set of operations, selected through the CNI_COMMAND environment variable. 
- ADD attaches a container to a network
- DEL removes the container from the network and releases the networking resources associated with it.
- CHECK verifies that an existing container network attachment is configured correctly.
- additional operations
 - VERSION to report supported specification versions
 - GC to clean up leaked resources
 - STATUS to report plugin readiness

 The runtime also provides environment variables that tell the plugin what to configure:

    •    CNI_NETNS points to the network namespace the plugin should configure.
    •    CNI_IFNAME names the interface to create inside that namespace.

For a pod’s primary network interface, CNI_IFNAME is typically set to eth0.


# Reaching a Pod on Another Node
On the same node, the packet never leaves the bridge, so it needs nothing from the physical network. When the destination pod is on a different node, the cluster network has to carry the packet between nodes. The pod IP addresses are usually not directly routable on that physical network.

A plugin has two broad ways to solve this: a tunnel or a routed dataplane.

## Using an Overlay Network
One approach is an overlay network, most commonly built with Virtual Extensible LAN (VXLAN)(opens in a new tab).

VXLAN wraps the pod’s original packet inside a UDP packet addressed from one node to the other. The physical network sees only ordinary node-to-node traffic and does not need to know about the pod IP addresses.

The pod packet remains intact inside the outer UDP packet. The node IP addresses carry the encapsulated traffic across the physical network, while the pod IP addresses remain inside the original packet.

![alt text](img/packetNode2NodeCNI.png)

## Using a Routed Dataplane
The other approach is a routed dataplane, where pod IP addresses are made routable on the network between nodes instead of being hidden inside a tunnel.

Each node acts as a router for its own pod subnet. The nodes learn one another’s pod subnets through entries in their routing tables, often distributed using the Border Gateway Protocol (BGP).

![alt text](img/packetNode2NodeRouting.png)

## Comunicacion pod a pod en diferentes nodos
```bash
# miro que nodos tengo
kubectl get nodes
NAME                                STATUS   ROLES    AGE   VERSION
aks-agentpool-36530001-vmss000000   Ready    <none>   8h    v1.36.5
aks-agentpool-36530001-vmss000001   Ready    <none>   8h    v1.36.5

# creo un pod en cada nodo
kubectl run netshoot1 \
  --image=nicolaka/netshoot \
  --namespace=network-lab \
  --restart=Never \
  --overrides='{"spec":{"nodeName":"aks-agentpool-36530001-vmss000001"}}' \
  --command -- sleep infinity

kubectl run netshoot2 \
  --image=nicolaka/netshoot \
  --namespace=network-lab \
  --restart=Never \
  --overrides='{"spec":{"nodeName":"aks-agentpool-36530001-vmss000000"}}' \
  --command -- sleep infinity

# compruebo que los pods están en cada nodo
kubectl get pods -n network-lab -o wide
NAME        READY   STATUS    RESTARTS   AGE   IP            NODE                                NOMINATED NODE   READINESS GATES
netshoot1   1/1     Running   0          47s   10.244.1.13   aks-agentpool-36530001-vmss000001   <none>
  <none>
netshoot2   1/1     Running   0          32s   10.244.0.30   aks-agentpool-36530001-vmss000000   <none>
  <none>

# miro lo veth de los pods
kubectl exec -n network-lab netshoot1 -- ip link show type veth
21: eth0@if22: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether 06:4f:b1:da:fc:e8 brd ff:ff:ff:ff:ff:ff link-netnsid 0

kubectl exec -n network-lab netshoot2 -- ip link show type veth
29: eth0@if30: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether f6:16:fd:c9:8a:89 brd ff:ff:ff:ff:ff:ff link-netnsid 0

# miro los veth en los nodos
# nodo vmss000001
kubectl debug node/aks-agentpool-36530001-vmss000001 -it --image=nicolaka/netshoot --profile=sysadmin

ip link show type veth | grep -A 1 '^22:'
22: azv8fa66ea71cc@if21: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether aa:aa:aa:aa:aa:aa brd ff:ff:ff:ff:ff:ff link-netnsid 0

# nodo vmss000000
kubectl debug node/aks-agentpool-36530001-vmss000000 -it --image=nicolaka/netshoot --profile=sysadmin

ip link show type veth | grep -A 1 '^30:'
30: azvdda2e930f49@if29: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether aa:aa:aa:aa:aa:aa brd ff:ff:ff:ff:ff:ff link-netnsid 0

# comprobamos el routing de los pods
# routing del pod1. Manda el tráfico al default gateway 169.254.1.1
kubectl exec -n network-lab netshoot1 -- ip route
default via 169.254.1.1 dev eth0 proto static
169.254.1.1 dev eth0 proto static scope link

 kubectl exec -n network-lab netshoot1 -- ip route get 10.244.0.30
10.244.0.30 via 169.254.1.1 dev eth0 src 10.244.1.13 uid 0
    cache

# routing del pod2. Manda el tráfico al default gateway 169.254.1.1
kubectl exec -n network-lab netshoot2 -- ip route
default via 169.254.1.1 dev eth0 proto static
169.254.1.1 dev eth0 proto static scope link

kubectl exec -n network-lab netshoot2 -- ip route get 10.244.1.13
10.244.1.13 via 169.254.1.1 dev eth0 src 10.244.0.30 uid 0
    cache

# miramos el routing entre nodos
# El nodo 1 utiliza su gateway por defecto para llegar
# a un pod alojado en el nodo 2
ip route
default via 10.224.0.1 dev eth0 proto dhcp src 10.224.0.4 metric 100
10.224.0.0/16 dev eth0 proto kernel scope link src 10.224.0.4 metric 100
10.224.0.1 dev eth0 proto dhcp scope link src 10.224.0.4 metric 100
10.244.1.13 dev azv8fa66ea71cc proto static
10.244.1.95 dev azvd38f801e26c proto static
10.244.1.173 dev azvc41628ba0f9 proto static
10.244.1.180 dev azvb4d79660e87 proto static
10.244.1.189 dev azv73c7799c719 proto static
168.63.129.16 via 10.224.0.1 dev eth0 proto dhcp src 10.224.0.4 metric 100
169.254.169.254 via 10.224.0.1 dev eth0 proto dhcp src 10.224.0.4 metric 100

# el nodo 1 para ir a un pod local va directo
ip route get 10.244.1.13
10.244.1.13 dev azv8fa66ea71cc src 10.224.0.4 uid 0
    cache

# el nodo 1 para ir a un pod en el nodo 2 va via su gateway por defecto
ip route get 10.244.0.30
10.244.0.30 via 10.224.0.1 dev eth0 src 10.224.0.4 uid 0
    cache

# en el nodo 2 para ir al nodo 1 usar el gateway por defecto
ip route
default via 10.224.0.1 dev eth0 proto dhcp src 10.224.0.5 metric 100
10.224.0.0/16 dev eth0 proto kernel scope link src 10.224.0.5 metric 100
10.224.0.1 dev eth0 proto dhcp scope link src 10.224.0.5 metric 100
10.244.0.22 dev azv6df04464e84 proto static
10.244.0.30 dev azvdda2e930f49 proto static
10.244.0.55 dev azvb07b2609062 proto static
10.244.0.127 dev azv002bb5eb8fa proto static
10.244.0.134 dev azvc4441b26ad8 proto static
10.244.0.144 dev azve21e0ed34e9 proto static
10.244.0.147 dev azv8777ab6dc23 proto static
10.244.0.182 dev azvee12f154d19 proto static
168.63.129.16 via 10.224.0.1 dev eth0 proto dhcp src 10.224.0.5 metric 100
169.254.169.254 via 10.224.0.1 dev eth0 proto dhcp src 10.224.0.5 metric 100

# el nodo 2 para ir a un pod local va directo
ip route get 10.244.0.30
10.244.0.30 dev azvdda2e930f49 src 10.224.0.5 uid 0
    cache

# el nodo 2 para ir a un pod en el nodo 1 via su gateway por defecto
ip route get 10.244.1.13
10.244.1.13 via 10.224.0.1 dev eth0 src 10.224.0.5 uid 0
    cache

# Este comando simula una consulta de routing para un paquete:
# - Con origen en el Pod 1
# - Con destino al Pod 2
# - Que entra en el nodo por la interfaz veth del Pod 1
ip route get 10.244.0.30 from 10.244.1.13 iif azv8fa66ea71cc
10.244.0.30 from 10.244.1.13 via 10.224.0.1 dev eth0
    cache iif azv8fa66ea71cc

# Este comando simula una consulta de routing para un paquete:
# - Con origen en el Pod 2.
# - Con destino al Pod 1.
# - Que entra en el nodo por la interfaz veth del Pod 2.
ip route get 10.244.1.13 from 10.244.0.30 iif azvdda2e930f49
10.244.1.13 from 10.244.0.30 via 10.224.0.1 dev eth0
    cache iif azvdda2e930f49

# genero trafico
kubectl exec -n network-lab netshoot1 -- ping -c 3 10.244.0.30

# veo las tablas de los vecinos
# pod1
kubectl exec -n network-lab netshoot1 -- ip neigh
10.224.0.4 dev eth0 lladdr aa:aa:aa:aa:aa:aa STALE
169.254.1.1 dev eth0 lladdr aa:aa:aa:aa:aa:aa REACHABLE

# pod2
kubectl exec -n network-lab netshoot2 -- ip neigh
169.254.1.1 dev eth0 lladdr aa:aa:aa:aa:aa:aa REACHABLE
10.224.0.5 dev eth0 lladdr aa:aa:aa:aa:aa:aa STALE

# nodo 1
ip neigh
10.244.1.13 dev azv8fa66ea71cc lladdr 06:4f:b1:da:fc:e8 STALE
10.244.1.189 dev azv73c7799c719 lladdr c6:67:55:88:bd:5c REACHABLE
10.244.1.180 dev azvb4d79660e87 lladdr 26:2f:e8:94:db:7d REACHABLE
10.244.1.95 dev azvd38f801e26c lladdr 42:07:50:88:62:15 REACHABLE
10.224.0.5 dev eth0 lladdr 12:34:56:78:9a:bc REACHABLE
10.224.0.1 dev eth0 lladdr 12:34:56:78:9a:bc REACHABLE
10.244.1.173 dev azvc41628ba0f9 lladdr 46:3d:a9:0d:95:40 REACHABLE

# nodo 2
ip neigh
10.224.0.4 dev eth0 lladdr 12:34:56:78:9a:bc REACHABLE
10.244.0.147 dev azv8777ab6dc23 lladdr aa:47:cd:44:89:c0 REACHABLE
10.244.0.182 dev azvee12f154d19 lladdr 2e:70:4c:7e:61:8a REACHABLE
10.244.0.144 dev azve21e0ed34e9 lladdr a2:6c:5b:21:d9:bc REACHABLE
10.224.0.1 dev eth0 lladdr 12:34:56:78:9a:bc REACHABLE
10.244.0.30 dev azvdda2e930f49 lladdr f6:16:fd:c9:8a:89 STALE
10.244.0.55 dev azvb07b2609062 lladdr 12:71:dd:c3:fd:42 REACHABLE
10.244.0.134 dev azvc4441b26ad8 lladdr ce:c5:ff:21:d0:d4 REACHABLE
10.244.0.127 dev azv002bb5eb8fa lladdr be:f2:3a:7a:7d:69 REACHABLE
10.244.0.22 dev azv6df04464e84 lladdr 0a:23:43:01:3e:35 REACHABLE

# miro la mac de los nodos
# nodo1
ip link show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 70:a8:a5:58:ce:31 brd ff:ff:ff:ff:ff:ff

# nodo2
ip link show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 7c:1e:52:70:7a:56 brd ff:ff:ff:ff:ff:ff

# miro el tipo de CNI plugin que tengo
az aks show \
  --resource-group lf \
  --name aks-lf \
  --query networkProfile \
  -o yaml
The behavior of this command has been altered by the following extension: aks-preview
advancedNetworking:
  enabled: false
  observability:
    enabled: false
  performance:
    accelerationMode: None
  security:
    advancedNetworkPolicies: None
    enabled: false
    transitEncryption: null
bastionProfile: null
dnsServiceIp: 10.0.0.10
ipFamilies:
- IPv4
kubeProxyConfig: null
loadBalancerProfile:
  allocatedOutboundPorts: null
  backendPoolType: nodeIPConfiguration
  clusterServiceLoadBalancerHealthProbeMode: null
  effectiveOutboundIPs:
  - id: /subscriptions/e4d5da9d-b9f6-4393-9a87-c301c4dec4ca/resourceGroups/MC_lf_aks-lf_westeurope/providers/Microsoft.Network/publicIPAddresses/3ef3bb43-13c3-45c3-9bec-0b5a2c3756c1
    resourceGroup: MC_lf_aks-lf_westeurope
  enableMultipleStandardLoadBalancers: null
  idleTimeoutInMinutes: null
  managedOutboundIPs:
    count: 1
    countIpv6: null
  outboundIPs: null
  outboundIpPrefixes: null
loadBalancerSku: Standard
natGatewayId: null
natGatewayProfile: null
networkDataplane: azure
networkMode: null
networkPlugin: azure
networkPluginMode: overlay
networkPolicy: none
outboundType: loadBalancer
podCidr: 10.244.0.0/16
podCidrs:
- 10.244.0.0/16
podLinkLocalAccess: IMDS
serviceCidr: 10.0.0.0/16
serviceCidrs:
- 10.0.0.0/16
staticEgressGatewayProfile: null

# veo el cidr para cada nodo
kubectl get nodenetworkconfigs.acn.azure.com -n kube-system \
  -o custom-columns='NODE:.metadata.name,NODE-IP:.status.networkContainers[*].nodeIP,POD-CIDR:.status.networkContainers[*].primaryIP,ASSIGNED-IPS:.status.assignedIPCount,TYPE:.status.networkContainers[*].type'
NODE                                NODE-IP      POD-CIDR        ASSIGNED-IPS   TYPE
aks-agentpool-36530001-vmss000000   10.224.0.5   10.244.0.0/24   256            overlay
aks-agentpool-36530001-vmss000001   10.224.0.4   10.244.1.0/24   256            overlay

# miro el tunel en los nodos
# nodo1
ip -br link
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
eth0             UP             70:a8:a5:58:ce:31 <BROADCAST,MULTICAST,UP,LOWER_UP>
enP47158s1       UP             70:a8:a5:58:ce:31 <BROADCAST,MULTICAST,SLAVE,UP,LOWER_UP>
azvc41628ba0f9@if5 UP             aa:aa:aa:aa:aa:aa <BROADCAST,MULTICAST,UP,LOWER_UP>
azvd38f801e26c@if11 UP             aa:aa:aa:aa:aa:aa <BROADCAST,MULTICAST,UP,LOWER_UP>
azv73c7799c719@if13 UP             aa:aa:aa:aa:aa:aa <BROADCAST,MULTICAST,UP,LOWER_UP>
azvb4d79660e87@if15 UP             aa:aa:aa:aa:aa:aa <BROADCAST,MULTICAST,UP,LOWER_UP>
azv8fa66ea71cc@if21 UP             aa:aa:aa:aa:aa:aa <BROADCAST,MULTICAST,UP,LOWER_UP>

# nodo2
ip -br link
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
eth0             UP             7c:1e:52:70:7a:56 <BROADCAST,MULTICAST,UP,LOWER_UP>
enP7925s1        UP             7c:1e:52:70:7a:56 <BROADCAST,MULTICAST,SLAVE,UP,LOWER_UP>
azv8777ab6dc23@if7 UP             aa:aa:aa:aa:aa:aa <BROADCAST,MULTICAST,UP,LOWER_UP>
azve21e0ed34e9@if11 UP             aa:aa:aa:aa:aa:aa <BROADCAST,MULTICAST,UP,LOWER_UP>
azvb07b2609062@if15 UP             aa:aa:aa:aa:aa:aa <BROADCAST,MULTICAST,UP,LOWER_UP>
azv6df04464e84@if17 UP             aa:aa:aa:aa:aa:aa <BROADCAST,MULTICAST,UP,LOWER_UP>
azv002bb5eb8fa@if19 UP             aa:aa:aa:aa:aa:aa <BROADCAST,MULTICAST,UP,LOWER_UP>
azvee12f154d19@if21 UP             aa:aa:aa:aa:aa:aa <BROADCAST,MULTICAST,UP,LOWER_UP>
azvc4441b26ad8@if27 UP             aa:aa:aa:aa:aa:aa <BROADCAST,MULTICAST,UP,LOWER_UP>
azvdda2e930f49@if29 UP             aa:aa:aa:aa:aa:aa <BROADCAST,MULTICAST,UP,LOWER_UP>

# miro si usan Azure Accelerated Networking mediante SR-IOV.
#nodo1
ethtool -i eth0
driver: hv_netvsc
version: 6.8.0-1073-azure
firmware-version: N/A
expansion-rom-version:
bus-info: 70a8a558-ce31-70a8-a558-ce3170a
supports-statistics: yes
supports-test: no
supports-eeprom-access: no
supports-register-dump: yes
supports-priv-flags: no

 aks-agentpool-36530001-vmss000001  ~  ethtool -i enP47158s1
driver: mlx5_core
version: 6.8.0-1073-azure
firmware-version: 16.30.5026 (MSF0000000012)
expansion-rom-version:
bus-info: b836:00:02.0
supports-statistics: yes
supports-test: yes
supports-eeprom-access: no
supports-register-dump: no
supports-priv-flags: yes

# nodo2
ethtool -i eth0
driver: hv_netvsc
version: 6.8.0-1073-azure
firmware-version: N/A
expansion-rom-version:
bus-info: 7c1e5270-7a56-7c1e-5270-7a567c1
supports-statistics: yes
supports-test: no
supports-eeprom-access: no
supports-register-dump: yes
supports-priv-flags: no

 aks-agentpool-36530001-vmss000000  ~  ethtool -i enP7925s1
driver: mlx5_core
version: 6.8.0-1073-azure
firmware-version: 16.30.5026 (MSF0000000012)
expansion-rom-version:
bus-info: 1ef5:00:02.0
supports-statistics: yes
supports-test: yes
supports-eeprom-access: no
supports-register-dump: no
supports-priv-flags: yes
```

captura de paquetes
Terminal 1 — Pod 1
Desde nuestra máquina de administración:

```bash
kubectl exec -it -n network-lab netshoot1 -- \
  tcpdump -n -e -vv -i eth0 icmp
tcpdump: listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
03:42:14.492531 06:4f:b1:da:fc:e8 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 5797, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 7, seq 1, length 64
03:42:14.495404 aa:aa:aa:aa:aa:aa > 06:4f:b1:da:fc:e8, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 62, id 46982, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 7, seq 1, length 64
03:42:15.494486 06:4f:b1:da:fc:e8 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 6794, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 7, seq 2, length 64
03:42:15.495469 aa:aa:aa:aa:aa:aa > 06:4f:b1:da:fc:e8, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 62, id 47309, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 7, seq 2, length 64
03:42:16.495555 06:4f:b1:da:fc:e8 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 7204, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 7, seq 3, length 64
03:42:16.496306 aa:aa:aa:aa:aa:aa > 06:4f:b1:da:fc:e8, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 62, id 47405, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 7, seq 3, length 64
```


Terminal 2 — Nodo 1, interfaz veth
Desde la sesión de debug del nodo 1:
```bash
tcpdump -n -e -vv -i azv8fa66ea71cc icmp
tcpdump: listening on azv8fa66ea71cc, link-type EN10MB (Ethernet), snapshot length 262144 bytes
03:42:14.492535 06:4f:b1:da:fc:e8 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 5797, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 7, seq 1, length 64
03:42:14.495402 aa:aa:aa:aa:aa:aa > 06:4f:b1:da:fc:e8, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 62, id 46982, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 7, seq 1, length 64
03:42:15.494490 06:4f:b1:da:fc:e8 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 6794, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 7, seq 2, length 64
03:42:15.495467 aa:aa:aa:aa:aa:aa > 06:4f:b1:da:fc:e8, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 62, id 47309, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 7, seq 2, length 64
03:42:16.495559 06:4f:b1:da:fc:e8 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 7204, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 7, seq 3, length 64
03:42:16.496304 aa:aa:aa:aa:aa:aa > 06:4f:b1:da:fc:e8, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 62, id 47405, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 7, seq 3, length 64
```

Terminal 3 — Nodo 1, interfaz eth0
Desde otra sesión de debug del nodo 1:
```bash
tcpdump -n -e -vv -i eth0 -c 6 \
  'icmp and host 10.244.1.13 and host 10.244.0.30'
tcpdump: listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
03:46:38.842279 70:a8:a5:58:ce:31 > 12:34:56:78:9a:bc, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 63558, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 8, seq 1, length 64
03:46:38.844080 7c:1e:52:70:7a:56 > 70:a8:a5:58:ce:31, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 20395, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 8, seq 1, length 64
03:46:39.843908 70:a8:a5:58:ce:31 > 12:34:56:78:9a:bc, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 63704, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 8, seq 2, length 64
03:46:39.844867 7c:1e:52:70:7a:56 > 70:a8:a5:58:ce:31, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 21096, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 8, seq 2, length 64
03:46:40.844988 70:a8:a5:58:ce:31 > 12:34:56:78:9a:bc, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 64347, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 8, seq 3, length 64
03:46:40.845666 7c:1e:52:70:7a:56 > 70:a8:a5:58:ce:31, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 21525, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 8, seq 3, length 64
6 packets captured
6 packets received by filter
0 packets dropped by kernel
```

Terminal 4 — Nodo 2, interfaz eth0
Desde una sesión de debug del nodo 2:
```bash
tcpdump -n -e -vv -i eth0 -c 6 \
  'icmp and host 10.244.1.13 and host 10.244.0.30'
tcpdump: listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
03:46:38.843080 70:a8:a5:58:ce:31 > 7c:1e:52:70:7a:56, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 63558, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 8, seq 1, length 64
03:46:38.843123 7c:1e:52:70:7a:56 > 12:34:56:78:9a:bc, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 20395, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 8, seq 1, length 64
03:46:39.844437 70:a8:a5:58:ce:31 > 7c:1e:52:70:7a:56, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 63704, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 8, seq 2, length 64
03:46:39.844481 7c:1e:52:70:7a:56 > 12:34:56:78:9a:bc, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 21096, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 8, seq 2, length 64
03:46:40.845258 70:a8:a5:58:ce:31 > 7c:1e:52:70:7a:56, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 64347, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 8, seq 3, length 64
03:46:40.845310 7c:1e:52:70:7a:56 > 12:34:56:78:9a:bc, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 63, id 21525, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 8, seq 3, length 64
6 packets captured
6 packets received by filter
0 packets dropped by kernel
```

Terminal 5 — Nodo 2, interfaz veth
```bash
tcpdump -n -e -vv -i azvdda2e930f49 icmp
tcpdump -n -e -vv -i azvdda2e930f49 icmp
tcpdump: listening on azvdda2e930f49, link-type EN10MB (Ethernet), snapshot length 262144 bytes
03:42:14.494133 aa:aa:aa:aa:aa:aa > f6:16:fd:c9:8a:89, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 62, id 5797, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 7, seq 1, length 64
03:42:14.494148 f6:16:fd:c9:8a:89 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 46982, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 7, seq 1, length 64
03:42:15.494971 aa:aa:aa:aa:aa:aa > f6:16:fd:c9:8a:89, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 62, id 6794, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 7, seq 2, length 64
03:42:15.494992 f6:16:fd:c9:8a:89 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 47309, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 7, seq 2, length 64
03:42:16.495902 aa:aa:aa:aa:aa:aa > f6:16:fd:c9:8a:89, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 62, id 7204, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 7, seq 3, length 64
03:42:16.495919 f6:16:fd:c9:8a:89 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 47405, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 7, seq 3, length 64
```

Terminal 6 — Pod 2
Desde nuestra máquina de administración:
```bash
kubectl exec -it -n network-lab netshoot2 --   tcpdump -n -e -vv -i eth0 icmp
tcpdump: listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
03:42:14.494135 aa:aa:aa:aa:aa:aa > f6:16:fd:c9:8a:89, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 62, id 5797, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 7, seq 1, length 64
03:42:14.494147 f6:16:fd:c9:8a:89 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 46982, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 7, seq 1, length 64
03:42:15.494973 aa:aa:aa:aa:aa:aa > f6:16:fd:c9:8a:89, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 62, id 6794, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 7, seq 2, length 64
03:42:15.494991 f6:16:fd:c9:8a:89 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 47309, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 7, seq 2, length 64
03:42:16.495904 aa:aa:aa:aa:aa:aa > f6:16:fd:c9:8a:89, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 62, id 7204, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.13 > 10.244.0.30: ICMP echo request, id 7, seq 3, length 64
03:42:16.495919 f6:16:fd:c9:8a:89 > aa:aa:aa:aa:aa:aa, ethertype IPv4 (0x0800), length 98: (tos 0x0, ttl 64, id 47405, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.0.30 > 10.244.1.13: ICMP echo reply, id 7, seq 3, length 64
```

Terminal 7 — Generar tráfico
Cuando las seis capturas estén escuchando, ejecutamos:
```bash
kubectl exec -n network-lab netshoot1 --   ping -c 3 10.244.0.30
PING 10.244.0.30 (10.244.0.30) 56(84) bytes of data.
64 bytes from 10.244.0.30: icmp_seq=1 ttl=62 time=2.88 ms
64 bytes from 10.244.0.30: icmp_seq=2 ttl=62 time=1.00 ms
64 bytes from 10.244.0.30: icmp_seq=3 ttl=62 time=0.771 ms

--- 10.244.0.30 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 0.771/1.552/2.884/0.946 ms
  ```

![alt text](img/packetNode2NodeFull.png)
