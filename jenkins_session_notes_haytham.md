# Jenkins Session Notes --- eng. Haytham

## CI/CD Tools

Examples of CI/CD platforms:

-   Jenkins
-   CircleCI
-   Travis CI
-   Spinnaker
-   Atlassian Bamboo
-   OneDev
-   Gitea
-   Gogs

------------------------------------------------------------------------

## Jenkins Basics

### Jenkins Jobs

-   **Freestyle Job**
    -   The simplest type of Jenkins job
    -   Used to run build scripts and commands directly

------------------------------------------------------------------------

## Nexus Repository

-   Default port: **8081**

### Run Nexus with Docker

``` bash
docker run -d   -p 8081:8081   --name nexus   -v nexus-data:/nexus-data   sonatype/nexus3
```

### Notes

-   `-p in:out` → Port mapping\
-   `-v` → Volume for persistent storage

------------------------------------------------------------------------

## Jenkins Directory

Common Jenkins home directory:

    /var/lib/jenkins/.jenkins

------------------------------------------------------------------------

## Jenkins Plugins

Plugin file types:

-   `.jpi`
-   `.hpi`

Example plugins:

-   **Timestamper Plugin** → Adds timestamps to build logs
-   **Blue Ocean Plugin** → Modern UI for Jenkins pipelines

------------------------------------------------------------------------

## Tools

### jq

Used for parsing JSON.

Example:

``` bash
jq -r .slip.advice
```

------------------------------------------------------------------------

### boxes

Tool to create ASCII boxes around text.

Install:

``` bash
sudo apt install boxes
```

Example usage:

``` bash
echo "Hello" | boxes
```

------------------------------------------------------------------------

## Jenkins Pipeline Example

``` groovy
pipeline {
    agent any

    tools {
        maven "M399"
    }

    stages {
        stage('Build') {
            steps {
                echo "Building project..."
            }
        }
    }
}
```

------------------------------------------------------------------------

## Jenkins UI

### Blue Ocean

Plugin that provides:

-   Modern Jenkins UI
-   Visual pipeline editor
-   Better pipeline visualization
