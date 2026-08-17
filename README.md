# Ollama Spring AI Demo

A Spring Boot web application that integrates with Ollama for AI-powered question answering. This project demonstrates how to use Spring AI to interact with locally-running Ollama models through a simple web interface.

## Project Overview

This application provides a web interface where users can ask questions and receive answers powered by Ollama, a local large language model platform. The application uses:

- **Spring Boot 4.1.0** - Java web framework
- **Spring AI 2.0.0** - AI integration library with Ollama support
- **Thymeleaf** - Server-side template engine for HTML rendering
- **Java 17** - Programming language
- **Maven** - Build automation tool

## Features

- 🤖 Ask Ollama questions through a web interface
- 🔄 Real-time question/answer processing
- 🎨 Clean and simple web UI built with Thymeleaf
- 📦 Easy setup with Maven

## Prerequisites

Before running this project, ensure you have:

- Java 17 or higher installed
- Maven 3.6+ installed
- Ollama installed and running locally
- An Ollama model pulled (e.g., `ollama pull llama2`)

## Getting Started

### 1. Start Ollama
First, make sure Ollama is running on your machine. By default, it listens on `http://localhost:11434`

```bash
ollama serve
```

### 2. Build the Project
Navigate to the project directory and build:

```bash
./mvnw clean install
```

Or if using Maven directly:

```bash
mvn clean install
```

### 3. Run the Application
Start the Spring Boot application:

```bash
./mvnw spring-boot:run
```

Or:

```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

### 4. Access the Web Interface
Open your browser and navigate to:

```
http://localhost:8080/showAskAnything
```

## Usage

1. Navigate to the application homepage
2. Enter your question in the text field
3. Click submit to get an answer from Ollama
4. The answer will be displayed on the same page

## Project Structure

```
ollama-demo/
├── src/
│   ├── main/
│   │   ├── java/com/example/demo/
│   │   │   ├── OllamaDemoApplication.java    - Main Spring Boot application
│   │   │   ├── AnswerAnyThingController.java - Web controller for Q&A
│   │   │   └── OllamaService.java            - Ollama integration service
│   │   └── resources/
│   │       └── templates/
│   │           └── askAnything.html          - Thymeleaf template
│   └── test/
│       └── java/com/example/demo/
│           └── OllamaDemoApplicationTests.java
├── pom.xml                                    - Maven configuration
├── mvnw / mvnw.cmd                            - Maven wrapper
└── README.md                                  - This file
```

## Configuration

The application connects to Ollama at `http://localhost:11434` by default. To modify the connection settings, update the application configuration files in `src/main/resources/`.

## Dependencies

Key dependencies managed through Maven:

- `spring-boot-starter-thymeleaf` - Template engine
- `spring-boot-starter-webmvc` - Spring MVC for web
- `spring-ai-starter-model-ollama` - Ollama model integration
- Spring AI BOM 2.0.0 - AI framework

## Testing

Run the test suite:

```bash
./mvnw test
```

Or:

```bash
mvn test
```

## Troubleshooting

### Connection refused to Ollama
- Ensure Ollama is running: `ollama serve`
- Check that Ollama is accessible at `http://localhost:11434`
- Verify your model is pulled: `ollama list`

### Port already in use
- Spring Boot runs on port 8080 by default. If in use, modify `application.properties`:
  ```properties
  server.port=8081
  ```

## Further Resources

- [Spring Boot Documentation](https://docs.spring.io/spring-boot/4.1.0/reference/)
- [Spring AI Documentation](https://docs.spring.io/spring-ai/reference/)
- [Ollama Documentation](https://github.com/ollama/ollama)
- [Thymeleaf Documentation](https://www.thymeleaf.org/)

## License

This project is provided as-is for educational and demonstration purposes.