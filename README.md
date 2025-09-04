# 🚀 ROS Noetic + Gazebo + MAVROS (Docker Compose)

Este projeto fornece um ambiente ROS Noetic com Gazebo Classic 11 e MAVROS rodando dentro de um container Docker. A simulação SITL do ArduPilot e o MAVProxy ficam no host (fora do container), para facilitar depuração e evitar conflitos de dependências no Ubuntu 24.

## 📦 Pré-requisitos

- **Ubuntu 22.04+ ou 24.04** (testado no 24.04)
- **Docker** e **Docker Compose**
- **X11** (para interface gráfica do Gazebo)


## 🏗️ Estrutura do Projeto

```
ros-dependencies/
├── docker-compose.yml          # Configuração do ambiente
├── ros_noetic_sim/
│   └── Dockerfile              # Imagem ROS Noetic + Gazebo + MAVROS
├── ws/                         # Workspace ROS (opcional)
└── README.md                   # Este arquivo
```

## 🚀 Como Usar

### 1. Clonar e Navegar

```bash
git clone <seu-repositorio>
cd ros-dependencies
```

### 2. Configurar X11 (para interface gráfica)

```bash
# Permitir conexões X11 do container
xhost +local:docker
```

### 3. Construir e Executar

```bash
# Construir a imagem (primeira vez)
docker-compose build

# Executar o ambiente
docker-compose up -d
```

### 4. Acessar o Container

```bash
# Em outro terminal, acessar o container
docker exec -it ros_noetic_sim bash

# Dentro do container, configurar ROS
source /opt/ros/noetic/setup.bash
```

## 🔧 Configurações

### Workspace ROS

O diretório `ws/` é montado como volume no container em `/root/ws`. Você pode:

1. Colocar seu workspace ROS em `ws/`
2. Compilar pacotes dentro do container
3. Fazer modificações que persistem no host

### Rede

O container usa `network_mode: host`, permitindo comunicação direta com:
- SITL do ArduPilot (porta 14550)
- MAVProxy (porta 14551)
- Outros serviços ROS no host

### GPU NVIDIA (Opcional)

Para usar GPU NVIDIA, descomente as linhas no `docker-compose.yml`:

```yaml
deploy:
  resources:
    reservations:
      devices:
        - capabilities: [gpu]
```

## 🛠️ Comandos Úteis

### Gerenciamento do Container

```bash
# Parar o ambiente
docker-compose down

# Reconstruir imagem
docker-compose build --no-cache

# Ver logs
docker-compose logs -f

# Executar comando específico
docker-compose run ros_noetic_sim bash
```

### Dentro do Container

```bash
# Verificar ROS
echo $ROS_PACKAGE_PATH

# Listar tópicos
rostopic list

# Verificar MAVROS
rosnode list | grep mavros

# Lançar Gazebo vazio
roslaunch gazebo_ros empty_world.launch

# Lançar Gazebo com mundo específico
roslaunch gazebo_ros <seu_mundo>.launch
```

## 🔌 Integração com ArduPilot SITL

### No Host (fora do container)

```bash
# Instalar ArduPilot SITL
git clone https://github.com/ArduPilot/ardupilot.git
cd ardupilot
git submodule update --init --recursive
./Tools/environment_install/install-prereqs-ubuntu.sh -y
. ~/.profile

# Executar SITL
cd ardupilot
./Tools/autotest/sim_vehicle.py -v ArduCopter --map --console
```

### Conectar MAVROS

```bash
# Dentro do container
roslaunch mavros apm.launch fcu_url:=udp://:14550@127.0.0.1:14550
```

## 🐛 Troubleshooting

### Problemas de X11

```bash
# Se Gazebo não abrir, verificar X11
echo $DISPLAY
xhost +local:docker

# Testar X11
docker run --rm -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix:rw osrf/ros:noetic-desktop-full xclock
```

### Problemas de Rede

```bash
# Verificar conectividade
docker exec -it ros_noetic_sim ping 127.0.0.1

# Verificar portas
netstat -tulpn | grep 14550
```

### Reconstruir Ambiente

```bash
# Limpar tudo e reconstruir
docker-compose down
docker system prune -a
docker-compose build --no-cache
docker-compose up
```

## 📚 Recursos Adicionais

- [ROS Noetic Documentation](http://wiki.ros.org/noetic)
- [Gazebo Classic Documentation](https://classic.gazebosim.org/)
- [MAVROS Documentation](http://wiki.ros.org/mavros)
- [ArduPilot SITL](https://ardupilot.org/dev/docs/sitl-simulator-software-in-the-loop.html)

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

---

**Nota**: Este ambiente foi testado no Ubuntu 24.04. Para outras distribuições, pode ser necessário ajustar as dependências.
