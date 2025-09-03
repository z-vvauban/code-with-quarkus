# 🚀 Quarkus Demo Setup Instructions

Please follow these steps to prepare your environment before the interview.

---

## 1️⃣ Retrieve the Code
Clone the repository:  
👉 [https://github.com/z-vvauban/code-with-quarkus](https://github.com/z-vvauban/code-with-quarkus)

---

## ☕ 2️⃣ Install Java 21
Ensure **Java 21** is installed on your machine.  
If not, download and install it before proceeding.

---

## 🖥️ 3️⃣ Prepare Your IDE
You can use your preferred IDE:
- IntelliJ IDEA
- NetBeans
- VS Code

---

## 🐳 4️⃣ Install Docker
Install **Docker Desktop** or an equivalent alternative such as:
- Rancher Desktop
- Podman

---

## ▶️ 5️⃣ Run Docker Compose
From the project root, start the containers:

```bash
docker-compose up -d
```

✅ Verify that all containers are running successfully.

## 🌐 6️⃣ Start the Quarkus Project
Run the Quarkus demo application:

```bash
./mvnw quarkus:dev
```

Then open:
👉 http://localhost:8080/hello

You should see the message:

```bash
Hello from Quarkus REST
```

## 🎯 Final Step

 - ✅ If everything works → we’ll move to live coding during the interview.
 - ⚠️ If something doesn’t work → please contact us so we can help you fix the issues.


Do you also want me to make a **quick checklist version** (just the essential commands and URLs) that candid