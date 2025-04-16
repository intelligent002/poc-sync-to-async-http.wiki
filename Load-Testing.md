![Apache JMeter](https://raw.githubusercontent.com/intelligent002/sync-to-async/refs/heads/main/charts/jmeter-50.png)

To evaluate the performance of the Sync-to-Async system under various load levels, use Apache JMeter CLI.

It will generate detailed HTML reports and run concurrent requests for specified duration.

💡 The provided test plan supports variable substitution: `${HOSTNAME}, ${THREADS}, ${DURATION}.`

## Running the tests from the same host where Docker Swarm is running:

### 🐧 Linux / macOS

```bash
docker run --rm --network sync-to-async -v "${PWD}/jmeter:/jmeter" -w /jmeter justb4/jmeter -n -t test.jmx -l results-5.jtl  -JHOSTNAME=rest -JTHREADS=5  -JDURATION=300 -e -o out-5;
sleep 300;
docker run --rm --network sync-to-async -v "${PWD}/jmeter:/jmeter" -w /jmeter justb4/jmeter -n -t test.jmx -l results-10.jtl -JHOSTNAME=rest -JTHREADS=10 -JDURATION=300 -e -o out-10;
sleep 300;
docker run --rm --network sync-to-async -v "${PWD}/jmeter:/jmeter" -w /jmeter justb4/jmeter -n -t test.jmx -l results-20.jtl -JHOSTNAME=rest -JTHREADS=20 -JDURATION=300 -e -o out-20;
sleep 300;
docker run --rm --network sync-to-async -v "${PWD}/jmeter:/jmeter" -w /jmeter justb4/jmeter -n -t test.jmx -l results-50.jtl -JHOSTNAME=rest -JTHREADS=50 -JDURATION=300 -e -o out-50;
```

### 🖥️ Windows CMD

```cmd
docker run --rm --network sync-to-async -v "%cd%\jmeter:/jmeter" -w /jmeter justb4/jmeter -n -t test.jmx -l results-5.jtl  -JHOSTNAME=rest -JTHREADS=5  -JDURATION=300 -e -o out-5 
timeout /t 300 >null
docker run --rm --network sync-to-async -v "%cd%\jmeter:/jmeter" -w /jmeter justb4/jmeter -n -t test.jmx -l results-10.jtl -JHOSTNAME=rest -JTHREADS=10 -JDURATION=300 -e -o out-10 
timeout /t 300 >null
docker run --rm --network sync-to-async -v "%cd%\jmeter:/jmeter" -w /jmeter justb4/jmeter -n -t test.jmx -l results-20.jtl -JHOSTNAME=rest -JTHREADS=20 -JDURATION=300 -e -o out-20 
timeout /t 300 >null
docker run --rm --network sync-to-async -v "%cd%\jmeter:/jmeter" -w /jmeter justb4/jmeter -n -t test.jmx -l results-50.jtl -JHOSTNAME=rest -JTHREADS=50 -JDURATION=300 -e -o out-50
```

### 💠 Windows PowerShell

```powershell
docker run --rm --network sync-to-async -v "${PWD}\jmeter:/jmeter" -w /jmeter justb4/jmeter -n -t test.jmx -l results-5.jtl  -JHOSTNAME=rest -JTHREADS=5  -JDURATION=300 -e -o out-5
Start-Sleep -Seconds 300
docker run --rm --network sync-to-async -v "${PWD}\jmeter:/jmeter" -w /jmeter justb4/jmeter -n -t test.jmx -l results-10.jtl -JHOSTNAME=rest -JTHREADS=10 -JDURATION=300 -e -o out-10
Start-Sleep -Seconds 300
docker run --rm --network sync-to-async -v "${PWD}\jmeter:/jmeter" -w /jmeter justb4/jmeter -n -t test.jmx -l results-20.jtl -JHOSTNAME=rest -JTHREADS=20 -JDURATION=300 -e -o out-20
Start-Sleep -Seconds 300
docker run --rm --network sync-to-async -v "${PWD}\jmeter:/jmeter" -w /jmeter justb4/jmeter -n -t test.jmx -l results-50.jtl -JHOSTNAME=rest -JTHREADS=50 -JDURATION=300 -e -o out-50
```

## 🌐 Offloading test execution to an external machine to isolate load:

If you want to load test the REST service from a different host (not in the Docker Swarm network):

> To use the external IP or DNS name of the REST host, replace HOSTNAME with that external address.

### Example (Linux/macOS from external machine):

```bash
docker run --rm --network sync-to-async -v "${PWD}/jmeter:/jmeter" -w /jmeter justb4/jmeter -n -t test.jmx -l results-5.jtl -JHOSTNAME=192.168.100.25 -JTHREADS=5 -JDURATION=300 -e -o out-5
```

🔒 Ensure firewall rules are correctly configured to allow access from outside.