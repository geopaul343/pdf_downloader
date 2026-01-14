# Drug Query Backend API

Production-ready Drug Query Backend system for Indian branded drugs and generic drug resolution, hosted on Google Cloud Platform.

## Architecture

- **CSNOServ**: Brand-to-generic resolution service (Apache Tomcat 10, Java 17)
- **DISB**: Drug Information Service Bundle (Spring Boot, Java 17)
- **API Gateway**: Orchestration layer (Python FastAPI)
- **Database**: PostgreSQL

## Project Structure

```
.
├── csnoserv/          # CSNOServ service (Tomcat/Java)
│   ├── src/           # Java source code
│   ├── pom.xml        # Maven configuration
│   └── Dockerfile     # Docker build file
├── disb/              # DISB service (Spring Boot/Java)
│   ├── src/           # Java source code
│   ├── pom.xml        # Maven configuration
│   └── Dockerfile     # Docker build file
├── api-gateway/       # API Gateway (Python FastAPI)
│   ├── main.py        # FastAPI application
│   ├── requirements.txt
│   └── Dockerfile     # Docker build file
├── database/          # Database schemas and migrations
│   └── init.sql       # PostgreSQL initialization script
├── gcp/               # Google Cloud deployment scripts
│   └── scripts/       # Deployment automation scripts
├── docker-compose.yml # Local development setup
└── ARCHITECTURE.md    # Detailed architecture documentation
```

## Quick Start (Local Development)

### Prerequisites

**Windows Setup (CSNOServ & DISB):**
- Java 11 (OpenJDK 11) - Already installed
- Apache Tomcat 10 - Already installed with CSNOServ deployed
- DISB v1.22 - Already installed and running on port 8085
- CSNOServ configured with SNOMED CT International + India National Extension

**API Gateway (Mac/Linux/Windows):**
- Python 3.11+
- Docker (optional, for containerized API Gateway)

### Option 1: Docker Compose (Recommended)

1. **Start all services**:
   ```bash
   docker-compose up --build
   ```
   
   This will:
   - Start PostgreSQL database
   - Build and start CSNOServ (Tomcat)
   - Build and start DISB (Spring Boot)
   - Build and start API Gateway (FastAPI)

2. **Wait for services to be ready** (about 1-2 minutes):
   ```bash
   # Check health
   curl http://localhost:8080/health  # CSNOServ
   curl http://localhost:8081/disb/health  # DISB
   curl http://localhost:8443/health  # API Gateway
   ```

3. **Test the API**:
   ```bash
   # Query by brand name
   curl "http://localhost:8443/api/drugs/query?name=Dolo%20650%20mg"
   
   # Query by generic name
   curl "http://localhost:8443/api/drugs/query?name=paracetamol"
   ```

### Option 2: Manual Setup

1. **Start PostgreSQL**:
   ```bash
   docker-compose up -d postgres
   ```

2. **Initialize database**:
   ```bash
   # Wait for PostgreSQL to be ready
   sleep 5
   
   # Run initialization script
   docker exec -i drug-query-postgres psql -U druguser -d drugquery < database/init.sql
   ```

3. **Build and run CSNOServ**:
   ```bash
   cd csnoserv
   mvn clean package
   # Deploy to Tomcat or run with embedded Tomcat
   ```

4. **Build and run DISB**:
   ```bash
   cd disb
   mvn clean package
   java -jar target/disb-1.0.0.jar
   ```

5. **Run API Gateway**:
   ```bash
   cd api-gateway
   pip install -r requirements.txt
   uvicorn main:app --host 0.0.0.0 --port 8443 --reload
   ```

## API Documentation

### Main Endpoint

**GET /api/drugs/query?name={drugName}**

Query drug by name (brand or generic).

**Examples:**
```bash
# Brand name
curl "http://localhost:8443/api/drugs/query?name=Dolo%20650%20mg"

# Generic name
curl "http://localhost:8443/api/drugs/query?name=paracetamol"
```

**Response:**
```json
{
  "drugId": "uuid",
  "brandName": "Dolo",
  "genericName": "paracetamol",
  "strength": "650 mg",
  "composition": {
    "activeIngredients": [{"name": "paracetamol", "strength": "650mg"}]
  },
  "indications": ["Fever", "Pain relief", "Headache"],
  "contraindications": ["Severe liver disease", "Allergy to paracetamol"],
  "dosage": {
    "adult": {"min": "500mg", "max": "1000mg", "frequency": "every 4-6 hours"}
  },
  "sideEffects": ["Nausea", "Rash"],
  "interactions": {},
  "snomedCode": "387458008",
  "atcCode": "N02BE01",
  "manufacturer": "Micro Labs",
  "sources": {
    "indian": {"csnoserv": true, "disb": true},
    "us": {"note": "US drug APIs integration pending"}
  }
}
```

### Health Check

**GET /health**

Check API Gateway and internal services health.

```bash
curl http://localhost:8443/health
```

## Internal Services

### CSNOServ (Running on Windows)

- **URL**: `http://localhost:8080`
- **Web UI**: `http://localhost:8080/csnoserv` (Configuration)
- **Web UI**: `http://localhost:8080/csnofinder` (Search Interface)
- **API Endpoints**:
  - `GET /csnoserv/api/search/search?term={name}&semantictag=real%20clinical%20drug` - Search branded drugs
  - `GET /csnoserv/api/search/search?term={name}&semantictag=clinical%20drug` - Search generic drugs

### DISB (Running on Windows)

- **URL**: `http://localhost:8085`
- **Swagger UI**: `http://localhost:8085/swagger-ui.html`
- **API Endpoints**:
  - `GET /dis/generic/{genericSctid}` - Get drug information by SNOMED CT concept ID
  - Returns: indications, contraindications, composition, doseForm, routeOfAdministration, drugTypes

**Note**: Both CSNOServ and DISB are already installed and configured on Windows. They run independently and are accessed by the API Gateway.

## Deployment to Google Cloud

See `gcp/README.md` for detailed deployment instructions.

### Quick GCP Setup

1. **Set environment variables**:
   ```bash
   export PROJECT_ID="your-gcp-project-id"
   export REGION="asia-south1"
   export ZONE="asia-south1-a"
   ```

2. **Run deployment scripts**:
   ```bash
   cd gcp/scripts
   chmod +x *.sh
   ./create-network.sh
   ./create-instance.sh
   ./setup-load-balancer.sh
   ```

3. **Deploy services** (manual steps required):
   - RDP into Windows instance
   - Install Java 17, Tomcat 10, PostgreSQL, Python 3.11
   - Deploy WAR/JAR files
   - Configure services

## Development

### API Gateway Development

```bash
cd api-gateway
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8443 --reload
```

### Testing Individual Services

**Test CSNOServ directly:**
```bash
# Search for brand
curl "http://localhost:8080/csnoserv/api/search/search?term=dolo&semantictag=real%20clinical%20drug"

# Search for generic
curl "http://localhost:8080/csnoserv/api/search/search?term=paracetamol&semantictag=clinical%20drug"
```

**Test DISB directly:**
```bash
# Get drug info (use conceptId from CSNOServ, e.g., 370151002 for paracetamol 650mg)
curl "http://localhost:8085/dis/generic/370151002"
```

**Test API Gateway:**
```bash
curl "http://localhost:8443/api/drugs/query?name=Dolo%20650%20mg"
curl "http://localhost:8443/api/drugs/query?name=paracetamol"
```

### Adding More Drugs

Drug data comes from:
- **CSNOServ**: SNOMED CT International + India National Extension (CDCI)
- **DISB**: Drug Information Service Bundle database

To add more drugs, you need to:
1. Import additional SNOMED CT releases into CSNOServ (via Configuration UI)
2. Update DISB database with new drug information

The API Gateway automatically uses whatever data is available in CSNOServ and DISB.

## Troubleshooting

### Services not starting

1. Check logs:
   ```bash
   docker-compose logs csnoserv
   docker-compose logs disb
   docker-compose logs api-gateway
   ```

2. Verify database connection:
   ```bash
   docker exec -it drug-query-postgres psql -U druguser -d drugquery -c "SELECT COUNT(*) FROM brands;"
   ```

### Port conflicts

If ports 8080, 8081, or 8443 are already in use, modify `docker-compose.yml` to use different ports.

### Database connection errors

Ensure PostgreSQL is fully started before services try to connect. The `depends_on` in docker-compose should handle this, but you may need to increase wait times.

## Next Steps

1. **Add real SNOMED CT/CDCI data**: Replace sample data with actual licensed databases
2. **Integrate US drug APIs**: Connect RxNorm, MedlinePlus, and DailyMed APIs
3. **Add authentication**: Implement API keys or OAuth for production
4. **Set up monitoring**: Configure Cloud Monitoring and alerting
5. **Implement caching**: Add Redis for frequently accessed drug data
6. **Scale horizontally**: Deploy multiple instances behind load balancer

## License

Proprietary - Healthcare System
# pdf_downloader
