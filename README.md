# WordPress de Alta Disponibilidade na AWS com Terraform e Docker
## ✅ Pré-requisitos

Antes de começar, certifique-se de ter o seguinte instalado e configurado:

  * **Terraform**
  * **Credenciais da AWS**: Configure suas próprias credênciais AWS pelo meio que preferir, seja pelo AWS CLI ou variáveis de ambiente.

## 📖 Resumo do Projeto

Este projeto utiliza o Terraform para provisionar uma infraestrutura completa, escalável e de alta disponibilidade para uma aplicação WordPress na AWS. A aplicação é executada em contêineres gerenciados por Docker e Docker Compose nas instâncias EC2 criadas pelo load balancer.

O Load Balancer, terá a função de direcionar cada uma das requisições dividindo igualmente entre as instâncias para que não haja uma sobrecarga no sistema que acabe derrubando a aplicação.

O Auto Scaling, irá trabalhar apenas quando a demanda definida, no caso desse projeto é 50% de estresse na máquina como pode ser visto nas politicas definidas no arquivo **asg.tf**, ou console da AWS em "Auto Scaling Group".

## 🏗️ Arquitetura da Solução

  * **VPC**: Uma VPC distribuída em duas Zonas de Disponibilidade.
  * **Sub-redes**:
      * **Públicas**: Hospedam o Application Load Balancer (ALB), que serve como ponto de entrada para o tráfego web.
      * **Privadas**: Hospedam as instâncias EC2, o banco de dados RDS e os mount targets do EFS, protegendo-os do acesso direto.
  * **Fluxo de Tráfego**: O usuário acessa o site através do DNS do ALB. O ALB distribui o tráfego HTTP (porta 80) para as instâncias EC2 dentro de um Auto Scaling Group.
  * **Aplicação**: As instâncias EC2 executam um contêiner Docker com a imagem oficial do WordPress. O `docker-compose` é utilizado para orquestrar o contêiner.
  * **Persistência de Dados**:
      * **Amazon RDS (MySQL)**: Um banco de dados gerenciado armazena posts, usuários e configurações do site.
      * **Amazon EFS**: Um sistema de arquivos compartilhado armazena todos os arquivos do WordPress (`/var/www/html`), incluindo uploads, temas e plugins, garantindo que todas as instâncias compartilhem os mesmos dados.


## 📂 Estrutura dos Arquivos

```
main.tf                 # Define o provedor AWS
variables.tf            # Declara todas as variáveis utilizadas
terraform.tfvars        # Arquivo principal para definir suas variáveis
vpc.tf                  # Cria a VPC, sub-redes, gateways e tabelas de rota
security_groups.tf      # Define as regras de firewall (ALB, EC2, RDS, EFS)
iam.tf                  # Cria a IAM Role para gerenciamento via AWS SSM
rds.tf                  # Provisiona o banco de dados MySQL no Amazon RDS
efs.tf                  # Provisiona o sistema de arquivos compartilhado Amazon EFS
alb.tf                  # Cria o Application Load Balancer, Target Group e Listener
asg.tf                  # Define o Launch Template e o Auto Scaling Group
user-data.sh     # Script de inicialização (instala Docker, monta EFS, etc.)
outputs.tf              # Define as saídas do projeto (DNS do Load Balancer para facilitar)
```
### O Que Cada Parte do Projeto Faz

* **VPC (A Rede):**
    É a nossa rede privada na AWS onde tudo roda. Eu a dividi em uma parte pública para o que precisa ficar na internet (o Load Balancer) e uma privada para proteger o resto (servidores e banco de dados).

* **Security Groups (Os Firewalls):**
    São as regras de firewall que dizem quem pode falar com quem. Configurei para que só o Load Balancer possa falar com os servidores WordPress, e só os servidores possam falar com o banco de dados.

* **Application Load Balancer (O Redirecionador):**
    É a porta de entrada do site. Ele recebe todo o tráfego e o distribui igualmente entre os servidores que estão funcionando. Se um servidor falhar, o ALB para de enviar tráfego para ele.

* **Auto Scaling Group e EC2 (Os Servidores Inteligentes):**
    Garante que sempre tenhamos pelo menos duas instâncias EC2 rodando. Se o site ficar muito movimentado e a CPU subir, ele cria mais instâncias sozinho. Quando o tráfego diminui, ele remove as extras para economizar dinheiro. As instâncias rodam o WordPress em **Docker**, então o ambiente é sempre o mesmo e fácil de replicar.

* **RDS (O Banco de Dados):**
    É o nosso banco de dados **MySQL**, mas gerenciado pela AWS. Ele guarda todos os posts, páginas e usuários do WordPress. A gente não precisa se preocupar com a manutenção dele.

* **EFS (A Memória Compartilhada):**
    É um sistema de arquivos na rede. Todas as imagens, temas e plugins que subimos no WordPress são salvos aqui. Assim, quando uma nova instância é criada pelo Auto Scaling, ela já tem acesso a todos os arquivos e o site continua consistente.

## ⚙️ Como Configurar

A única configuração necessária é no arquivo `terraform.tfvars`. Crie este arquivo e preencha as variáveis com os seus valores desejados.

Exemplo de `terraform.tfvars`:

```terraform
# Credenciais para o banco de dados RDS
db_username = "xxxxxxxx"
db_password = "xxxxxxxx"
```

## 🚀 Como Implantar (Deploy)

Com os pré-requisitos instalados e a configuração feita, execute os seguintes comandos no terminal, dentro do diretório do projeto:

1.  **Inicializar o Terraform:**
    Este comando baixa os plugins necessários para interagir com a AWS.

    ```bash
    terraform init
    ```

2.  **Planejar a Execução:**
    O Terraform irá mostrar todos os recursos que serão criados. É uma boa prática revisar o plano antes de aplicar.

    ```bash
    terraform plan
    ```

3.  **Aplicar a Configuração:**
    Este comando irá criar toda a infraestrutura na sua conta AWS. A execução pode levar vários minutos.

    ```bash
    terraform apply
    ```

    O Terraform pedirá uma confirmação. Digite `yes` e pressione **Enter**.

Após a conclusão, o Terraform exibirá o DNS do seu site na seção `Outputs`.

## 🔬 Verificação e Testes

Após o deploy, é crucial verificar se os principais componentes de alta disponibilidade estão funcionando.

### Testando o EFS

Este teste garante que os arquivos (como imagens de mídia) são persistidos e compartilhados entre as instâncias.

1.  Acesse o site usando o DNS do ALB e complete a instalação do WordPress.
2.  No painel de admin, vá em **Mídia \> Adicionar nova** e faça o upload de uma imagem.
3.  Vá ao **Console da AWS \> EC2 \> Auto Scaling Groups**, selecione o grupo do projeto e termine uma das instâncias.
4.  Aguarde o ASG lançar uma nova instância.
5.  Recarregue o site. A imagem que você subiu deve continuar visível, provando que ela foi salva no EFS e não no disco local da instância terminada.

### Testando o Load Balancer

Este teste garante que o ALB está redirecionando o tráfego corretamente em caso de falha.

1.  Acesse **EC2 \> Target Groups**, selecione o grupo do projeto e veja que ambas as instâncias estão com o status `healthy`.
2.  Conecte-se a uma das instâncias via **Session Manager**.
3.  Pare o serviço do WordPress com o comando:
    ```bash
    cd /mnt/efs
    sudo docker-compose down
    ```
4.  No console do Target Group, observe o status da instância mudar para `unhealthy` após alguns instantes.
5.  Recarregue seu site no navegador. Ele deve continuar funcionando normalmente, pois o ALB redirecionou todo o tráfego para a instância saudável.
6.  Para restaurar, execute `sudo docker-compose up -d` na instância.

### Testando o Auto Scaling Group

Esse teste garante que o ASG está escalonando as EC2 de acordo com a demanda.

1. Instale a ferramenta de linha de comando siege
   ```bash
   sudo apt-get install siege
   ```
2. Sobrecarregue o sistema acima de 50% de CPU Utilization com o comando
   ```bash
   siege -c 60 -t 6M http://SEU-ALB-DNS-AQUI.elb.amazonaws.com/
   ```
   -c 60: Define 26 usuários concorrentes (concurrency).
  -t 6M: Define a duração do teste para 6 minutos (Time).
3. Observe na aba EC2>Auto Scaling Group o monitoramento do seu ASG ou no CloudWatch, o CPU Utilization subindo para acima de 50%.
4. Espere até que o ASG crie uma nova instância que poderá ver na aba EC2>Instâncias.
5. CTRL+C para desativar o siege.

## 💣 Destruindo a Infraestrutura

```bash
terraform destroy
```

Execute o seguinte comando e confirme digitando `yes`:


### **Replicando a Infraestrutura Manualmente no Site da AWS**

**Objetivo:** Criar uma arquitetura WordPress de alta disponibilidade, escalável e segura.

#### **Fase 1: Construindo a Fundação da Rede (VPC)**

*Nesta fase, criaremos a rede privada onde todos os nossos recursos irão residir.*

1.  **Acesse o serviço VPC** no console da AWS.
2.  Clique em **"Criar VPC"**.
3.  Selecione a opção **"VPC e mais"**. Isso cria a VPC, sub-redes, gateways e tabelas de rota de uma só vez.
4.  **Configure os seguintes campos:**
    * **Nome:** `wordpressproject-vpc`
    * **Bloco de CIDR IPv4 da VPC:** `10.0.0.0/16`
    * **Número de zonas de disponibilidade (AZs):** 2
    * **Número de sub-redes públicas:** 2 (ex: `10.0.1.0/24`, `10.0.2.0/24`)
    * **Número de sub-redes privadas:** 2 (ex: `10.0.101.0/24`, `10.0.102.0/24`)
    * **Gateways NAT:** 1 por AZ
    * **Endpoints da VPC:** Nenhum
5.  Clique em **"Criar VPC"**. Aguarde alguns minutos até que todos os componentes (VPC, Sub-redes, Internet Gateway, NAT Gateway e Tabelas de Rota) sejam criados.

#### **Fase 2: Definindo as Regras de Segurança (Security Groups & IAM)**

*Nesta fase, criaremos as "portas e crachás" do nosso ambiente: os firewalls e as permissões.*

1.  **Crie os Security Groups (Firewalls):**
    * No console, vá para **EC2 > Segurança > Security Groups**.
    * Crie os 4 grupos de segurança a seguir, sempre associando-os à VPC `wordpressproject-vpc` que você acabou de criar.
    * **Para o Load Balancer (`wordpressproject-alb-sg`):**
        * Adicione uma **regra de entrada**: Tipo `HTTP`, Porta `80`, Origem `Qualquer lugar (0.0.0.0/0)`.
    * **Para as Instâncias WordPress (`wordpressproject-wordpress-sg`):**
        * Adicione uma **regra de entrada**: Tipo `HTTP`, Porta `80`, Origem **Customizada** e selecione o security group `wordpressproject-alb-sg`.
    * **Para o Banco de Dados (`wordpressproject-rds-sg`):**
        * Adicione uma **regra de entrada**: Tipo `MYSQL/Aurora`, Porta `3306`, Origem **Customizada** e selecione o security group `wordpressproject-wordpress-sg`.
    * **Para o Sistema de Arquivos (`wordpressproject-efs-sg`):**
        * Adicione uma **regra de entrada**: Tipo `NFS`, Porta `2049`, Origem **Customizada** e selecione o security group `wordpressproject-wordpress-sg`.

2.  **Crie a IAM Role (o "Crachá" de Permissão):**
    * Vá para o serviço **IAM**.
    * No menu à esquerda, clique em **Funções (Roles)** e depois em **"Criar função"**.
    * **Tipo de entidade confiável:** Serviço da AWS.
    * **Caso de uso:** EC2.
    * **Adicionar permissões:** Na barra de pesquisa, procure por `AmazonSSMManagedInstanceCore` e marque a caixa de seleção.
    * **Nome da função:** `wordpressproject-instance-role`.
    * Finalize a criação da função.

#### **Fase 3: Provisionando os Serviços de Dados (EFS e RDS)**

*Nesta fase, criaremos os serviços que irão armazenar os arquivos e os dados do nosso site.*

1.  **Crie o Sistema de Arquivos EFS:**
    * Vá para o serviço **Amazon EFS** e clique em **"Criar sistema de arquivos"**.
    * **Nome:** `wordpressproject-efs`.
    * **VPC:** Selecione a `wordpressproject-vpc`.
    * **Personalize as configurações:** Na etapa de "Configurações de rede", certifique-se de que os pontos de montagem (mount targets) estão nas **duas sub-redes privadas** e que o security group associado a eles é o `wordpressproject-efs-sg`.
    * Conclua a criação.

2.  **Crie o Banco de Dados RDS:**
    * Vá para o serviço **Amazon RDS** e clique em **"Criar banco de dados"**.
    * **Método de criação:** Criação padrão.
    * **Opções do mecanismo:** MySQL.
    * **Versão:** MySQL 8.0.x.
    * **Modelo:** Dev/Test.
    * **Configurações:**
        * **Nome da instância:** `wordpressproject-rds`.
        * **Credenciais:** Defina um usuário e uma senha. **Anote essa senha, você precisará dela mais tarde!**
        * **Classe da instância:** Selecione `db.t3.micro`.
    * **Conectividade:**
        * **VPC:** Selecione a `wordpressproject-vpc`.
        * **Grupo de sub-redes:** Deixe o RDS criar um novo grupo usando as sub-redes privadas.
        * **Acesso público:** **Não**.
        * **Grupo de segurança da VPC:** Escolha "Selecionar existentes" e selecione o `wordpressproject-rds-sg`.
    * **Configuração adicional:**
        * **Nome inicial do banco de dados:** `wordpressprojectdb`.
    * Conclua a criação. Este passo pode levar de 10 a 15 minutos.

#### **Fase 4: Configurando a Aplicação (ALB, Launch Template e ASG)**

*Nesta fase final, criaremos a infraestrutura que executa e expõe nossa aplicação WordPress.*

1.  **Crie o Launch Template (Modelo de Instância):**
    * Vá para **EC2 > Instâncias > Launch Templates** e clique em **"Criar launch template"**.
    * **Nome:** `wordpressproject-lt`.
    * **AMI:** Procure por "Amazon Linux 2023" e selecione a versão mais recente (x86).
    * **Tipo de instância:** `t2.micro`.
    * **Perfil da instância do IAM:** Selecione a função `wordpressproject-instance-role`.
    * **Grupos de segurança:** Selecione o `wordpressproject-wordpress-sg`.
    * **Detalhes avançados > User data:** Cole o conteúdo do script `user-data.sh` aqui. **Importante:** Você precisará substituir manualmente as variáveis `${...}` pelos valores reais (ex: o DNS do EFS e o endpoint do RDS que você acabou de criar).

2.  **Crie o Application Load Balancer (ALB):**
    * Vá para **EC2 > Load Balancing > Load Balancers** e clique em **"Criar Load Balancer"**.
    * **Tipo:** Application Load Balancer.
    * **Nome:** `wordpressproject-alb`.
    * **Esquema:** Voltado para a Internet.
    * **Rede:** Selecione a `wordpressproject-vpc` e as **duas sub-redes públicas**.
    * **Grupo de segurança:** Selecione o `wordpressproject-alb-sg`.
    * **Listeners:** Protocolo `HTTP`, Porta `80`.
    * **Ação padrão:** Encaminhar para um novo grupo de destino (Target Group).
        * **Nome do grupo de destino:** `wordpressproject-tg`.
        * **Tipo:** Instâncias.
        * **Protocolo e Porta:** `HTTP` e `80`.
        * **Verificações de saúde (Health checks):** Caminho `/`.
    * Conclua a criação.

3.  **Crie o Auto Scaling Group (ASG):**
    * Vá para **EC2 > Auto Scaling > Auto Scaling Groups** e clique em **"Criar Auto Scaling group"**.
    * **Nome:** `wordpressproject-asg`.
    * **Launch template:** Selecione o `wordpressproject-lt` que você criou.
    * **Rede:** Selecione a `wordpressproject-vpc` e as **duas sub-redes privadas**.
    * **Balanceamento de carga:** Anexe a um grupo de destino de balanceador de carga existente e selecione o `wordpressproject-tg`.
    * **Tamanho do grupo:**
        * **Capacidade desejada:** 2
        * **Mínima:** 2
        * **Máxima:** 4
    * **Políticas de escalonamento:** Adicione uma política do tipo **"Escalabilidade de monitoramento do objetivo"** (`Target tracking`), com a métrica `Utilização média da CPU` e um valor alvo de `50`.
    * Conclua a criação.

#### **Fase 5: Verificação Final**

1.  Aguarde alguns minutos para que as instâncias do ASG sejam iniciadas e fiquem saudáveis no Target Group.
2.  Vá para a tela de **Load Balancers**, copie o **Nome DNS** do seu `wordpressproject-alb`.
3.  Cole o DNS no seu navegador. A tela de instalação do WordPress deve aparecer!
