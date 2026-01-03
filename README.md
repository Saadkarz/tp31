# 🐰 TP31 - Microservices Spring Boot avec RabbitMQ

<div align="center">

![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)

**Réalisé par : Saad Karzouz**

*Microservices Spring Boot avec messagerie asynchrone RabbitMQ et persistance MySQL*

</div>

---

## 📋 Table des matières

- [Architecture](#-architecture)
- [Prérequis](#-prérequis)
- [Structure du Projet](#-structure-du-projet)
- [Installation](#-installation)
- [Mini-Projet 1 : Messagerie JSON](#mini-projet-1--messagerie-json)
- [Mini-Projet 2 : Messagerie + Persistence MySQL](#mini-projet-2--messagerie--persistence-mysql)
- [Démonstrations](#-démonstrations)
- [Points d'apprentissage](#-points-dapprentissage)
- [Conclusion](#-conclusion)

---

## 🏗️ Architecture

### Vue d'ensemble

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    ARCHITECTURE MICROSERVICES RABBITMQ                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                        MINI-PROJET 1                              │   │
│  │                                                                   │   │
│  │   ┌──────────┐      ┌──────────────┐      ┌──────────────┐       │   │
│  │   │ Producer │─────▶│   RabbitMQ   │─────▶│   Consumer   │       │   │
│  │   │  :8123   │ JSON │   Exchange   │      │    :8223     │       │   │
│  │   └──────────┘      │    (Topic)   │      └──────────────┘       │   │
│  │                     └──────────────┘                              │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                        MINI-PROJET 2                              │   │
│  │                                                                   │   │
│  │   ┌──────────┐      ┌──────────────┐      ┌──────────────┐       │   │
│  │   │ Producer │─────▶│   RabbitMQ   │─────▶│   Consumer   │       │   │
│  │   │  :8081   │ User │   Exchange   │      │    :8080     │       │   │
│  │   └──────────┘      │   (Direct)   │      └──────┬───────┘       │   │
│  │                     └──────────────┘             │               │   │
│  │                                                  ▼               │   │
│  │                                           ┌──────────┐           │   │
│  │                                           │  MySQL   │           │   │
│  │                                           │  testdb  │           │   │
│  │                                           └──────────┘           │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Composants

| Mini-Projet | Composant | Port | Description |
|-------------|-----------|------|-------------|
| 1 | Producer | 8123 | Publie des messages JSON |
| 1 | Consumer | 8223 | Consomme et affiche les messages |
| 2 | Producer | 8081 | Publie des objets User |
| 2 | Consumer | 8080 | Consomme et persiste dans MySQL |

### Configuration RabbitMQ

| Mini-Projet | Exchange | Type | Queue | Routing Key |
|-------------|----------|------|-------|-------------|
| 1 | `2ite_micro_message_exchange` | Topic | `2ite_micro_message_queue` | `message_routingKey` |
| 2 | `user.exchange` | Direct | `user.queue` | `user.routingkey` |

---

## ⚙️ Prérequis

- ☕ **Java JDK 17+**
- 📦 **Maven 3.8+**
- 🐳 **Docker & Docker Compose**
- 🐰 **RabbitMQ** (fourni via Docker)
- 🗄️ **MySQL** (fourni via Docker)

### Ports utilisés

| Service | Port | Description |
|---------|------|-------------|
| RabbitMQ AMQP | 5672 | Protocole de messagerie |
| RabbitMQ UI | 15672 | Interface de gestion |
| MySQL | 3306 | Base de données |

---

## 📁 Structure du Projet

```
tp31/
├── 📄 docker-compose.yml           # Infrastructure Docker
├── 📄 README.md                    # Documentation
├── 📂 Screenshots/                 # Captures d'écran
│
├── 📂 spring-rabbitmq-producer/    # Mini-Projet 1 - Producer
│   ├── src/main/java/
│   │   └── com/oussama/
│   │       ├── config/             # Configuration RabbitMQ
│   │       ├── controller/         # REST Controller
│   │       ├── dto/                # CustomMessage DTO
│   │       └── publisher/          # RabbitMQ Publisher
│   └── pom.xml
│
├── 📂 spring-rabbitmq-consumer/    # Mini-Projet 1 - Consumer
│   ├── src/main/java/
│   │   └── com/oussama/
│   │       ├── config/             # Configuration RabbitMQ
│   │       ├── dto/                # CustomMessage DTO
│   │       └── consumer/           # RabbitMQ Listener
│   └── pom.xml
│
├── 📂 microservices-messaging-producer/  # Mini-Projet 2 - Producer
│   ├── src/main/java/
│   │   └── oussama/microservices/
│   │       ├── config/             # Configuration RabbitMQ
│   │       ├── controller/         # REST Controller
│   │       └── entity/             # User Entity
│   └── pom.xml
│
└── 📂 microservices-messaging-consumer/  # Mini-Projet 2 - Consumer
    ├── src/main/java/
    │   └── oussama/microservices/
    │       ├── config/             # Configuration RabbitMQ
    │       ├── entity/             # User Entity (JPA)
    │       ├── repository/         # UserRepository
    │       └── consumer/           # RabbitMQ Listener + Persistence
    └── pom.xml
```

---

## 🚀 Installation

### 1. Démarrer l'infrastructure Docker

```bash
# Démarrer RabbitMQ et MySQL
docker-compose up -d

# Vérifier que les services sont healthy
docker ps
```

### 2. Accéder à RabbitMQ Management

- **URL** : http://localhost:15672
- **Credentials** : `guest` / `guest`

### 📸 RabbitMQ Overview

![RabbitMQ Overview](Screenshots/rabbitmq_overview.png)

*Dashboard principal de RabbitMQ Management UI*

---

## Mini-Projet 1 : Messagerie JSON

### Description

Communication asynchrone entre Producer et Consumer via RabbitMQ avec sérialisation JSON.

### Compilation et Lancement

```bash
# Terminal 1 - Producer (port 8123)
cd spring-rabbitmq-producer
mvn clean package -DskipTests
mvn spring-boot:run

# Terminal 2 - Consumer (port 8223)
cd spring-rabbitmq-consumer
mvn clean package -DskipTests
mvn spring-boot:run
```

### Test avec cURL

```bash
curl -X POST http://localhost:8123/publish \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello from TP31 - Saad Karzouz"}'
```

**Réponse attendue :**
```
Message Published
```

### 📸 Exchanges RabbitMQ

![RabbitMQ Exchanges](Screenshots/rabbitmq_exchanges_page.png)

*Liste des exchanges incluant `2ite_micro_message_exchange` (type: topic)*

### 📸 Queues RabbitMQ

![RabbitMQ Queues](Screenshots/rabbitmq_queues_list.png)

*Liste des queues avec `2ite_micro_message_queue`*

### 📸 Contenu des Messages

![Message Content](Screenshots/rabbitmq_message_content.png)

*Payload JSON du message reçu dans la queue*

### 📸 Service Producer Actif

![Producer Service](Screenshots/producer_service.png)

*Le service Producer est actif sur le port 8123*

---

## Mini-Projet 2 : Messagerie + Persistence MySQL

### Description

Extension du Mini-Projet 1 avec persistence des messages dans MySQL via Spring Data JPA.

### Compilation et Lancement

```bash
# Terminal 1 - Producer (port 8081)
cd microservices-messaging-producer
mvn clean package -DskipTests
mvn spring-boot:run

# Terminal 2 - Consumer (port 8080)
cd microservices-messaging-consumer
mvn clean package -DskipTests
mvn spring-boot:run
```

### Test avec cURL

```bash
curl -X POST http://localhost:8081/api/produce \
  -H "Content-Type: application/json" \
  -d '{"userId": "1", "userName": "Saad Karzouz"}'
```

**Réponse attendue :**
```
user sent: User(userId=1, userName=Saad Karzouz)
```

### Vérification MySQL

```bash
# Accéder à MySQL dans le conteneur
docker exec -it mysql-rabbitmq mysql -uroot -e "SELECT * FROM testdb.user;"
```

**Résultat attendu :**
```
+----+--------+---------------+
| id | userId | userName      |
+----+--------+---------------+
| 1  | 1      | Saad Karzouz  |
+----+--------+---------------+
```

### 📸 Queue Details

![Queue Details](Screenshots/rabbitmq_queue_details.png)

*Détails de la queue avec les bindings configurés*

### 📸 Bindings

![Bindings](Screenshots/rabbitmq_bindings.png)

*Liaison entre exchange et queue avec routing key*

---

## 🎯 Démonstrations

### Flux de données Mini-Projet 1

```
┌────────────────┐     POST /publish    ┌───────────────┐
│    Client      │────────────────────▶│   Producer    │
│  (Postman/cURL)│                      │   :8123       │
└────────────────┘                      └───────┬───────┘
                                                │
                                    RabbitTemplate.convertAndSend()
                                                │
                                                ▼
                                    ┌───────────────────┐
                                    │    RabbitMQ       │
                                    │ Topic Exchange    │
                                    └─────────┬─────────┘
                                              │
                                    Routing Key Match
                                              │
                                              ▼
                                    ┌───────────────────┐
                                    │      Queue        │
                                    │ 2ite_micro_msg... │
                                    └─────────┬─────────┘
                                              │
                                    @RabbitListener
                                              │
                                              ▼
                                    ┌───────────────────┐
                                    │    Consumer       │
                                    │     :8223         │
                                    │   (Log message)   │
                                    └───────────────────┘
```

### Flux de données Mini-Projet 2

```
┌────────────────┐    POST /api/produce  ┌───────────────┐
│    Client      │─────────────────────▶│   Producer    │
│  (Postman/cURL)│                       │    :8081      │
└────────────────┘                       └───────┬───────┘
                                                 │
                                     RabbitTemplate.convertAndSend()
                                                 │
                                                 ▼
                                     ┌───────────────────┐
                                     │    RabbitMQ       │
                                     │  Direct Exchange  │
                                     └─────────┬─────────┘
                                               │
                                     Routing Key Match
                                               │
                                               ▼
                                     ┌───────────────────┐
                                     │      Queue        │
                                     │    user.queue     │
                                     └─────────┬─────────┘
                                               │
                                     @RabbitListener
                                               │
                                               ▼
                                     ┌───────────────────┐
                                     │    Consumer       │
                                     │     :8080         │
                                     └─────────┬─────────┘
                                               │
                                     userRepository.save()
                                               │
                                               ▼
                                     ┌───────────────────┐
                                     │      MySQL        │
                                     │     testdb        │
                                     │   table: user     │
                                     └───────────────────┘
```

---

## 📚 Points d'apprentissage

### 1. Configuration RabbitMQ

```java
// Déclaration d'un Exchange
@Bean
public TopicExchange exchange() {
    return new TopicExchange("2ite_micro_message_exchange");
}

// Déclaration d'une Queue
@Bean
public Queue queue() {
    return new Queue("2ite_micro_message_queue");
}

// Binding entre Exchange et Queue
@Bean
public Binding binding(Queue queue, TopicExchange exchange) {
    return BindingBuilder.bind(queue).to(exchange).with("message_routingKey");
}
```

### 2. Sérialisation JSON

```java
// Configuration du MessageConverter
@Bean
public MessageConverter messageConverter() {
    return new Jackson2JsonMessageConverter();
}

// Configuration du RabbitTemplate
@Bean
public AmqpTemplate template(ConnectionFactory factory) {
    RabbitTemplate template = new RabbitTemplate(factory);
    template.setMessageConverter(messageConverter());
    return template;
}
```

### 3. Publication de Messages

```java
@Service
public class RabbitMQPublisher {
    
    @Autowired
    private RabbitTemplate rabbitTemplate;
    
    public void publishMessage(CustomMessage message) {
        rabbitTemplate.convertAndSend(exchange, routingKey, message);
    }
}
```

### 4. Consommation de Messages

```java
@Component
public class RabbitMQConsumer {
    
    @RabbitListener(queues = "2ite_micro_message_queue")
    public void consume(CustomMessage message) {
        log.info("Message reçu: {}", message);
    }
}
```

### 5. Persistence JPA

```java
@Service
public class UserConsumer {
    
    @Autowired
    private UserRepository userRepository;
    
    @RabbitListener(queues = "user.queue")
    public void consume(User user) {
        userRepository.save(user);  // Persistence MySQL
    }
}
```

---

## 🔧 Troubleshooting

| Problème | Solution |
|----------|----------|
| Port 5672 déjà utilisé | Vérifier qu'aucune autre instance RabbitMQ n'est lancée |
| Erreur connexion MySQL | Vérifier que MySQL est démarré et que `testdb` existe |
| Messages non reçus | Vérifier que les noms (exchange, queue, routing key) sont identiques |
| Erreur Jackson | Vérifier que les classes DTO sont identiques côté Producer et Consumer |
| Exchange not found | Démarrer le Consumer avant le Producer pour créer l'exchange |

---

## 🎉 Conclusion

Ce TP nous a permis de maîtriser :

| Concept | Description |
|---------|-------------|
| **Messagerie asynchrone** | Communication découplée entre microservices |
| **RabbitMQ** | Broker de messages avec exchanges et queues |
| **Sérialisation JSON** | Jackson2JsonMessageConverter pour la conversion |
| **Spring AMQP** | Abstraction Spring pour RabbitMQ |
| **Spring Data JPA** | Persistence des messages dans MySQL |
| **Docker Compose** | Orchestration de l'infrastructure |

### ✅ Résultats obtenus

- 🐰 Communication asynchrone fonctionnelle via RabbitMQ
- 📨 Sérialisation/Désérialisation JSON automatique
- 🗄️ Persistence des données dans MySQL
- 🐳 Infrastructure conteneurisée avec Docker
- 📊 Monitoring via RabbitMQ Management UI

---

<div align="center">

**Réalisé avec ❤️ par Saad Karzouz**

*Master IASD - Année académique 2025/2026*

</div>
