# Mini Project-Working with Helm Chart

## Step 1: Customize Your Helm Chart

Understanding Helm Charts, Values, and Templates

Why Helm Charts Are Needed:

   - Helm charts are packages or collections of pre-configured Kubernetes resources.

   - They simplify the deployment and management of applications in Kubernetes by bundling all necessary resources into a single, manageable unit.

   - Helm charts promote reusability and consistency,    allowing you to define, install, and upgrade even the  most complex Kubernetes applications easily.  


What are Charts, Values and Templates:

   - Charts: A Helm chart is a directory with a predefined structure. It contains think of it as a recipe with instructions on how to create and run a Kubernetes application.

   - Values: The `values.yaml` file inside a chart provides configuration values for a chart's templates. These values can be overridden during chart installation or upgrades, allowing for flexibility and customization without altering the chart's core logic.

   - Templates: The `templates/` directory contains the template files. These are standard Kubernetes YAML files with placeholders (`{{" .Values.SomeParameter "}}`). Helm dynamically fills these placeholders with the values from the `values.yaml` file or override values provided during runtime. This allows you to customize the deployment without changing the actual YAML files.


1. Explore the `webapp` Directory:

   - Navigate to the `Webapp` directory created by Helm. Inside, you'll find:
    
    - `Chart.yaml` : Contains metadata about the chart such as name, version, and description.

    - `values.yaml` : Provides configuration values that Helm will inject into the templates. Here you set default configuration values.

    - `templates/`: Contains the template files that will generate Kubernetes manifest files. These templates reference the values defined in `values.yaml`.

2. Modify `values.yaml`:

    - Open `values.yaml` in a text editor.

    - Set the image to use the Nginx stable version
 
    ```
    replicaCount: 2

    image:
        repository: nginx
        tag: stable
        pullPolicy: IfNotPresent
    ```

    - This configuration will deploy two replicas (`replicaCount: 2`) of the Nginx server.

    - Save your changes.

3. Customize `templates/deployment.yaml`:

    - Open the `deployment.yaml` file in the templates/` directory.

    - Remove the line below from under `spec.template.spec.containers.resources`.

    ```
    {"{- toYaml .Values.resources | nindent 12 "}}
    ```

    - Add a simple resources request and limit under `spec.template.spec.containers.resources`. This helps Kubernetes manage resources efficiently. 

    ```
    resources:
       requests:
         memory: "128Mi"
         cpu: "100m"
       limits:
          memory: "256Mi"
          cpu: "200m"
    ```
4. Commit and Push Changes:

    ```
    git add .
    git commit -m "Customized Helm chart"
    git push
    ```

### Step 2: Deploying Your Application

1. Deploy with Helm: Navigate to the root of your project directory `helm-web-app`

   Deploy the the application on Kubernetes using the below command:
   
   ### You have to follow up this steps to get it done.
  - Create a root directory named `helm-web-app` then `cd` into the root directory.
  
  ![The Image below shows the creation of helm-web-app and cd into the root directory](image/helm-web-app-directory.png)

  - The create a **helm web app** by using this command `helm create webapp`.

  ![The Image shows the creation of helm web app](image/helm-create-webapp.png)

  After creating helm web app, then use `ls` command to see chart.yaml, values.yaml and templates as stated above. Below is the Image showing showing creating process.

  ![The Image shows the created `helm webapp`](image/ls-webapp.png)

  Before application can be deployed using the command below `helm install my-webapp ./webapp` Minikube has to be installed, for window users follow the process in the Image but `power shell` is recommend then use as an administrator.

  ![The Image shows the installation of the Minikube using power-shell](image/choco-install-minikube.png)


  Final steps, make sure Kubernetes is running.

  STEP 1 — Enable Kubernetes in Docker Desktop

    Open Docker Desktop

    Click Settings ⚙️

    Go to Kubernetes

    ✅ Check Enable Kubernetes

    Click Apply & Restart

    Wait until Docker says:

    ![The Image shows the running kubernetes and the process of the configuration ](image/kubectl-config-&-nodes.png)
   
   Then, after the pre-requisite then you can proceed to run the command below.
   
   ```
   helm install my-webapp ./webapp
   ```
    ![The Image shows the webapp installed](image/webapp-installed.png)

2. Check Deployment:

    ```
    kubectl get deployments
    ```
![The Image shows the kubectl gets deployments](image/kubectl-gets-deployments.png)

3. Visit Application URL: Get the application URL by running these commands:

 Below are the command configuration before the final result.

![The Images shows the steps process](image/kubectl-gets-pods.png)


![The Images shows the steps process](image/kubectl-port-forwarding.png)

    ```
    export POD_NAME=$(kubectl get pods --namespace default -l "app.kubernetes.io/name=webapp,app.kubernetes.io/instance=my-webapp" -o jsonpath="{".items[0].metadata.name"}")

    export CONTAINER_PORT=$(kubectl get pod --namespace default $POD_NAME -o jsonpath="{".spec.containers[0].ports[0].containerPort"}")

    kubectl --namespace default port-forward $POD_NAME 8081:$CONTAINER_PORT
    ```
 Visit http://127.0.0.1:8080 to use your application

![The Image shows the webserver finally installed](image/web-server-installed.png)