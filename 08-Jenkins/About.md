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
Jenkins widely used to implement CI/CD .
CI (Continuous Integration) : Means Automatically integrate, Build, and Test code changes.
CD (Continuous Delivery)    : Means keep software ready for release.
CD (Continuous Deployment)  : Means Automatically release tested changes to production.

## 6. What is jenkins pipeline ?
A jenkins pipeline is collection of automated stages that define the complete process of building, testing, and deploying an application.

## 7. What is difference between freestyle project and pipeline ?
A freestyle is a traditional jenkins job configured mainly through the web interface, while pipeline defines automated workflow as code, usually in a Jenkinsfile . Pipeline supports multiple stages, parallel execution, version control and complex CI/CD workflow.

## 8. 