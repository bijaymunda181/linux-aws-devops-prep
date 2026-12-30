## 1. Jenkins
Jenkins is an open-source automation server used to automate software development tasks, especially building, testing, and deploying application.</br>
In simple word, jenkins automatically perform tasks that developers and system administrator would have to do manually.

## 2. Why do we use jenkins
We use jenkins to :
- automate application deployment
- Automate code building, testing
- Reduce manual error
- save time
- Implement CI/CD pipeline
- Deploy applications consistency across multiple servers.

## 3. Problem jenkins solves
Before jenkins, many tasks were perform manually.</br>
For Example, whenever developer update application code, an administrator had to :</br>
1. Download the latest code
2. Build the application
3. Test the application
4. copy application to server
5. Restart application server
This process takes time, especially when multiple servers are involved.</br>
**How Jenkins solve this problem:**</br>
Jenkins automates this steps through a pipeline. Once new code is pushed to GitHub, jenkins can automatically execute the configuration tasks.

## 4. How does jenkins works ?
- **Developer** Write application code
- **Git/GitHub** store source code
-  **Jenkins** detect code changes and starts the pipeline
- **Build**----> **Test**----> **Deploy**
- **Application Server**, Latest application is deployed.

## 5. What is CI/CD ?
Jenkins widely used to implement CI/CD .</br>
- CI (Continuous Integration) : Means Automatically integrate, Build, and Test code changes.</br>
- CD (Continuous Delivery)    : Means keep software ready for release.</br>
- CD (Continuous Deployment)  : Means Automatically release tested changes to production.</br>

## 6. What is jenkins pipeline ?
A jenkins pipeline is collection of automated stages that define the complete process of building, testing, and deploying an application.

## 7. What is difference between freestyle project and pipeline ?
A freestyle is a traditional jenkins job configured mainly through the web interface, while pipeline defines automated workflow as code, usually in a Jenkinsfile . Pipeline supports multiple stages, parallel execution, version control and complex CI/CD workflow.

## 8. Type of jenkins jobs ?
There are mainly 3 types of jobs in jenkins:
1. **Freestyle Project**</br>
- The basic type of Jenkins job.
- Configured through the Jenkins UI.
- We can execute shell commands, build steps, and post-build actions.
- No Jenkinsfile is required.</br>
**Example:** Execute a shell script to install an application.
2. **Pipeline**</br>
- Used to automate the CI/CD process.
- Defined using a Jenkinsfile.
- Contains stages such as Build, Test, and Deploy.
- Supports automation through code.</br>
**Example:** Build an application, test it, and deploy it to an AWS EC2 instance.
3. **Multibranch Pipeline**
- Automatically detects multiple branches from a Git repository.
- Each branch can have its own Jenkinsfile.
- Jenkins automatically creates and runs pipelines for eligible branches. </br>
**Example:** A GitHub repository has ```main```, ```dev```, and ```feature``` branches. Jenkins detects these branches and runs their respective pipelines.</br>

**Remember:** 
- Freestyle = Configure through UI.
- Pipeline = Write pipeline as code.
- Multibranch = Automatically manage pipelines for multiple branches
- 