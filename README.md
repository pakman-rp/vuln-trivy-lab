# Vuln Trivy Lab

## Cara Scan

### 1. Scan Dependency
trivy fs .

### 2. Scan Secret
trivy fs --scanners secret .

### 3. Scan Config
trivy config .

### 4. Scan Container
docker build -t vuln-app .
trivy image vuln-app
