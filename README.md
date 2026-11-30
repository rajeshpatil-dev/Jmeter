# 🚀 Run Multiple JMeter Scripts Using Docker Compose

This guide explains how to execute different Apache JMeter (`.jmx`) test plans using Docker Compose.

It covers two approaches:

1. **One-time execution:** Run a specific JMX file without changing `docker-compose.yml`.
2. **Reusable execution (recommended):** Use the `TEST_NAME` environment variable to select a JMX file and generate separate result files and HTML reports.

---

## 📁 Project Structure

Example project layout:

```text
Jmeter/
├── docker-compose.yml
├── Dockerfile
├── tests/
│   ├── sample.jmx
│   ├── login_test.jmx
│   └── checkout.jmx
├── results/
├── data/
└── plugins/
```

The `volumes` section in Docker Compose maps these host directories into the container:

| Project directory | Container directory |
|---|---|
| `./tests` | `/jmeter/tests` |
| `./results` | `/jmeter/results` |
| `./data` | `/jmeter/data` |
| `./plugins` | `/opt/jmeter/custom-plugins` |

> **Note:** Run the commands below from the directory containing `docker-compose.yml`.

---

# Option 1: Run a Specific JMX File (One-Time Execution)

Use this option when you want to run one JMeter script without changing the Compose configuration.

### Step 1: Place the JMX file in the tests directory

For example, save the script here on Windows:

```text
D:\Workspace\Jmeter\tests\login_test.jmx
```

In your Ubuntu/WSL terminal, navigate to the project directory and check that the file is available:

```bash
cd /mnt/d/Workspace/Jmeter
ls tests/
```

Confirm that `login_test.jmx` appears in the listing.

### Step 2: Run the JMeter test in Docker

```bash
docker compose run --rm jmeter \
  -Jsearch_paths=/opt/jmeter/custom-plugins \
  -n \
  -t /jmeter/tests/login_test.jmx \
  -l /jmeter/results/login_result.jtl \
  -e \
  -o /jmeter/results/login-report
```

### Command explanation

| Parameter | Purpose |
|---|---|
| `docker compose run` | Creates and runs a one-off container for the service |
| `--rm` | Removes the one-off container after it exits |
| `-Jsearch_paths=...` | Adds the custom JMeter plugin search path |
| `-n` | Runs JMeter in non-GUI mode |
| `-t` | Specifies the JMX test plan |
| `-l` | Specifies the JTL results file |
| `-e` | Generates the HTML dashboard from the results |
| `-o` | Specifies the HTML report output directory |

### Step 3: Verify the execution

A successful run should show a message similar to:

```text
Creating the tree successfully using /jmeter/tests/login_test.jmx
```

Check the results directory on Windows:

```text
D:\Workspace\Jmeter\results\
├── login_result.jtl
└── login-report/
    └── index.html
```

- **`login_result.jtl`** contains the test execution results.
- **`login-report/`** contains the generated HTML dashboard.
- Open **`login-report/index.html`** in a browser to view the report.

> **Important:** JMeter requires the HTML report output directory specified by `-o` to be empty or not to exist. If you run the same test again, delete or rename the previous report directory first. Also choose a new JTL filename, or intentionally replace the old results file.

---

# Option 2: Parameterize `docker-compose.yml` (Recommended)

If you regularly run multiple JMeter scripts, you can avoid editing the Docker Compose file for every test.

Configure the service once to use an environment variable named `TEST_NAME`. You can then select a test by passing its filename **without the `.jmx` extension**.

### Step 1: Open the project directory

```bash
cd /mnt/d/Workspace/Jmeter
```

### Step 2: Update `docker-compose.yml`

Use the following configuration:

```yaml
services:
  jmeter:
    build:
      context: .
      args:
        JMETER_VERSION: "5.6.3"

    image: custom-jmeter:latest

    volumes:
      - ./tests:/jmeter/tests
      - ./results:/jmeter/results
      - ./data:/jmeter/data
      - ./plugins:/opt/jmeter/custom-plugins

    command:
      - "-Jsearch_paths=/opt/jmeter/custom-plugins"
      - "-n"
      - "-t"
      - "/jmeter/tests/${TEST_NAME:-sample}.jmx"
      - "-l"
      - "/jmeter/results/${TEST_NAME:-sample}.jtl"
      - "-e"
      - "-o"
      - "/jmeter/results/${TEST_NAME:-sample}-report"
```

**How the default works:**

- If `TEST_NAME` is supplied, Compose uses that value.
- If `TEST_NAME` is not supplied, `${TEST_NAME:-sample}` defaults to `sample`.

For example, `TEST_NAME=login_test` resolves the paths to:

```text
/jmeter/tests/login_test.jmx
/jmeter/results/login_test.jtl
/jmeter/results/login_test-report
```

> **Why is `container_name` omitted?** A fixed container name can cause name conflicts when running multiple Compose projects or concurrent executions. Letting Compose manage the container name is more flexible.

### Step 3: Validate the resolved configuration

Run:

```bash
TEST_NAME=login_test docker compose config
```

Inspect the resolved `command` section. It should contain:

```text
/jmeter/tests/login_test.jmx
/jmeter/results/login_test.jtl
/jmeter/results/login_test-report
```

### Step 4: Execute different JMeter scripts

Run the following commands from the directory containing `docker-compose.yml`.

**Example 1: Run `login_test.jmx`**

```bash
TEST_NAME=login_test docker compose up --build
```

**Example 2: Run `checkout.jmx`**

```bash
TEST_NAME=checkout docker compose up --build
```

**Example 3: Run the default `sample.jmx`**

```bash
docker compose up --build
```

Because no `TEST_NAME` is supplied, Compose uses `sample.jmx`.

> **Tip:** `--build` asks Compose to build the image before starting the service. Once the image is built and your Dockerfile has not changed, you can omit `--build` for subsequent runs:
>
> ```bash
> TEST_NAME=login_test docker compose up
> ```

### Step 5: Verify the generated results

Each test name gets its own JTL file and HTML report directory:

```text
results/
├── login_test.jtl
├── login_test-report/
│   └── index.html
├── checkout.jtl
├── checkout-report/
│   └── index.html
├── sample.jtl
└── sample-report/
    └── index.html
```

**Benefits:**

- No need to edit `docker-compose.yml` for each test.
- Select a test by changing one environment variable.
- Keep results from different test plans in separate files and folders.
- Reuse the same Docker image and configuration.

> **Important:** Do not run the same `TEST_NAME` concurrently. Runs with the same name share the same JTL and report paths. Before rerunning a test with the same name, remove or rename its old report directory. If you need to preserve history, use unique run-specific output names.

---

# Step 6: Commit and Push Changes to GitHub

After updating and validating `docker-compose.yml`, commit the changes to your repository.

### 1. Check the modified files

```bash
git status
```

### 2. Stage the Docker Compose file

```bash
git add docker-compose.yml
```

### 3. Commit the changes

```bash
git commit -m "Parameterize TEST_NAME in Docker Compose"
```

### 4. Push to GitHub

```bash
git push
```

Verify that the push completes successfully and that the updated `docker-compose.yml` appears in your GitHub repository.

---

## ⚖️ Option 1 vs. Option 2

| Feature | Option 1: One-time command | Option 2: `TEST_NAME` variable |
|---|---|---|
| Edit Compose configuration | No | Yes, once |
| Command length | Longer | Shorter |
| Select different JMX files | Change command paths | Change variable |
| Separate result/report paths | Configure manually | Generated from test name |
| Best suited for | Occasional runs | Regular execution of multiple scripts |

---

## 🛠️ Troubleshooting and Best Practices

1. **Run from the correct directory:** Execute Docker Compose commands from the folder containing `docker-compose.yml`.
2. **Check the JMX filename:** Confirm that the requested `.jmx` file exists under `tests/`. The `TEST_NAME` value is case-sensitive on Linux filesystems.
3. **Check report output directories:** JMeter HTML report generation requires an empty or non-existing output directory. Remove or rename the previous report directory before rerunning the same test.
4. **Avoid concurrent output collisions:** Do not run two executions with the same test name at the same time because they use the same output paths.
5. **Use non-GUI mode:** Use `-n` for command-line performance test execution.
6. **Review the HTML dashboard:** Open the generated `index.html` file in a browser after the test completes.
7. **Keep test data organized:** Store test data under `data/` and ensure that JMX file paths refer to the correct container paths.
8. **Protect sensitive data:** Do not commit passwords, access tokens, production data, or other secrets to GitHub.

---

## ✅ Final Recommendation

For regular performance testing, **Option 2 (the `TEST_NAME` environment variable approach)** is recommended.

It provides a reusable Docker Compose configuration and makes it easy to execute different JMeter test plans without repeatedly changing the configuration file.

**Happy Performance Testing! 🚀**
