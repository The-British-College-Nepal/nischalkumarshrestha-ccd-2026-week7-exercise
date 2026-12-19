# Week 7 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `calculator-webservice` (`target/calculator-webservice-1.0.0.jar`) to **AWS Elastic Beanstalk (Corretto 21 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Nischal Kumar Shrestha
- **Student ID:** c7576168
- **AWS Region:** ap-southeast-2
- **Elastic Beanstalk URL:** http://ccd-week7-calculator-env.eba-ka4qf4mb.ap-southeast-2.elasticbeanstalk.com
- **Info Endpoint Tested (`/api/info`):** `http://ccd-week7-calculator-env.eba-ka4qf4mb.ap-southeast-2.elasticbeanstalk.com/api/info` returned HTTP 200 `{"service":"calculator-webservice","student":"Nischal Kumar Shrestha"}`
- **Cleanup Confirmed (EB Environment Terminated):** Yes (terminated `ccd-week7-calculator-env` and deleted application `ccd-week7-calculator`)

## Reflection & Observations
1. On AWS Elastic Beanstalk's Java SE / Corretto 21 platform (`64bit Amazon Linux 2023`), the nginx reverse proxy forwards external port `80` traffic to port `5000` by default (or the `PORT` environment variable if configured). Using `server.port=${PORT:5000}` ensures Spring Boot binds to `PORT` when Elastic Beanstalk supplies it and falls back to `5000` locally, so health checks on `GET /` and API requests route properly without custom proxy configuration.
2. Running `CalculatorClient` against `http://ccd-week7-calculator-env.eba-ka4qf4mb.ap-southeast-2.elasticbeanstalk.com` with `a = 20` and `b = 4` returned HTTP `200` JSON for all four operations: `ADD -> 24.0`, `SUBTRACT -> 16.0`, `MULTIPLY -> 80.0`, and `DIVIDE -> 5.0`. Testing `a = 20` and `b = 0` returned `DIVIDE [400] -> {"error":"Cannot divide by zero"}`, confirming graceful HTTP `400` error handling on AWS.
3. REST/JSON uses lightweight, human-readable payloads (around 50 bytes per response) compared to verbose SOAP/WSDL XML envelopes and schema headers. On the client side, REST works directly with any standard HTTP library (such as Java 21's built-in `java.net.http.HttpClient` or Postman), whereas SOAP requires WSDL discovery and generated service-reference proxies (`dotnet-svcutil`).
4. Locally, `pom.xml` requires Java 21, so Amazon Corretto 21 and Apache Maven 3.9.9 were set up to run all 5 unit/integration tests and package `calculator-webservice-1.0.0.jar` (`mvn clean package`). On AWS Elastic Beanstalk (`Corretto 21 running on 64bit Amazon Linux 2023/4.14.8`), the platform automatically detected the uploaded JAR, generated a `Procfile`, and reached `Health: Ok` cleanly on deployment `v1`.
5. Terminating unused Elastic Beanstalk environments removes the underlying EC2 instance, Elastic IP, and associated networking/storage resources, stopping hourly EC2 runtime billing and preserving AWS Free Tier hours.
