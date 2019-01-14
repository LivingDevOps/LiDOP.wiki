## Step 1 Start LiDOP
**On a windows machine, use cmd or powershell and not git bash for executing vagrant up**
1. Clone the Git Repository - git clone https://github.com/LivingDevOps/LiDOP.git <br/>
2. Go to the Lidop Directory - cd lidop <br/>
3. Start Lidop Virtual Machine - vagrant up <br/>

## Step 2 Create Service
**Use Jenkins**
1. Go to Environment <br/>
2. Use Create_Service and build with Parameters for each Service <br/>
 a. Selenium <br/>
 b. SonarQube <br/>
![Create_Service](https://github.com/LivingDevOps/LiDOP/blob/master/wiki/pictures/create_service.png?raw=true)<br/>

## Step 3 Load Plugins
1. Go to LiDOP <br/>
2. Load Plugin <br/>
3. Build with Parameters <br/>
 a. Select Repo <br/>
 b. Set Clone Repo (Tick CopyRepository)<br/>
 c. Build the pipeline <br/>
![Load Plugin](https://github.com/LivingDevOps/LiDOP/blob/master/wiki/pictures/load_plugins.png?raw=true)<br/>

## Step 4 Build App
1. Move back to the Jenkins main overview <br/> 
2. Select your {PROJECTNAME} folder <br/>
3. Select [Build_Application] pipeline <br/>
4. Build Now<br/>
![Build Now](https://github.com/LivingDevOps/LiDOP/blob/master/wiki/pictures/build_now.png?raw=true)<br/>

## Step 5 Check Demo Page
1. Check build history to find the link [goto APP] <br/>
2. Right-click on APP and open in new TAB <br/>
3. See the demo page displayed <br/><br/>
Link to Demo Page:<br/> [http://10.20.30.40:9100/](http://10.20.30.40:9100/)ttp://10.20.30.40:9100/<br/>

## Step 6 Change Demo Page
**Use GitBucket**  
1. Sign in <br/>
2. DemoProject/app/src/app.js <br/>
3. Change message in Line 19 <br/>
![App.js](https://github.com/LivingDevOps/LiDOP/blob/master/wiki/pictures/app.js.png?raw=true)<br/>
4. Checkin<br/><br/>
Link to Gitbucket:<br/> [http://10.20.30.40/gitbucket](http://10.20.30.40/gitbucket)<br/>

## Step 7 Pipeline Check
1. Check pipeline in Jenkins <br/>
2. Check App page <br/>


## Step 8 Check Test GitBucket
**Use GitBucket**
1. DemoProject/app/test/integration/test.js <br/>
2. Change Text in Line 58 <br/>
![Change Name](https://github.com/LivingDevOps/LiDOP/blob/master/wiki/pictures/test.js.png?raw=true)<br/>
3. Checkin change <br/>
4. GoTo Jenkins and check Pipeline <br/>
5. Goto LiDOP Main Page <br/>
 a. Click Selenium Icon, encounter Selenium Node <br/>
 b. How is the app tested? <br/><br/>
Link to Gitbucket:<br/> [http://10.20.30.40/gitbucket](http://10.20.30.40/gitbucket)<br/><br/> Link to Lidop MainPage:<br/> [http://10.20.30.40/](http://10.20.30.40/)<br/>
<br/>


## Step 9 [Quality Assurance] SonarQube 
**Use Sonarqube, Gitbucket and Jenkins**
1. Show SonarQube <br/>
2. Go to Gitbucket <br/>
2.1 change App/src/app.js <br/>
2.2 Duplicate line “5” <br/>
![App.js](https://github.com/LivingDevOps/LiDOP/blob/master/wiki/pictures/app2.js.png?raw=true)<br/>
2.3 Commit change <br/>
2.4 Check Pipeline <br/>
3. Check SonarQube <br/> 
3.1 Go to the failed Project <br/>
 3.1.1 Click on Coverage on new Code <br/>
 3.1.2 Choose the App.js File <br/>
 3.1.3 Select the line with the error <br/>
   3.1.1.1 Open <br/> 
   3.1.1.2 Resolve as won’t fix <br/>
![App.js](https://github.com/LivingDevOps/LiDOP/blob/master/wiki/pictures/app3.PNG?raw=true)<br/>
   3.1.1.3 Add Comment <br/>
3.2 Rebuild pipeline <br/>
3.2.1 Result green<br/>


## Step 10 [Change Stages] Deployment
**Gitbucket and Jenkins**
1. Goto Bitbucket build/App.Jenkinsfile <br/>
2. Change Line 63 to stage(“Deploy App for Testing”){ <br/>
3. Copy Line 63 – 77 <br/>
4. Add it after Line 98, we are creating a new Stage <br/>
 a. Rename Stage Deploy App for Pro <br/>
 b. Change Port to 9110 <br/>
 c. Commit Change <br/>
5. Check App <br/>
 a. /port/9110 <br/><br/>
Link to Demo Page:<br/> [http://10.20.30.40:9110/](http://10.20.30.40:9110/)<br/>

## Step 11 ELK (Monitoring)
**Use Jenkins, ELK**
1. Goto Environment <br/>
2. Create Service ELK <br/>
3. Check on LiDOP Main Page for ELK <br/>
4. Click on ELK icon <br/>
5. Kibana view loads <br/>
5. Goto Dashboards and select [Metricbeat Docker] Overview <br/>
6. Check containers running on LiDOP <br/>
 a. How many are running? <br/>
7. Goto Dashboards <br/>
 a. Select [Metricbeat System] Host overview <br/>
8. Check the HOST information collected by ELK <br/>
 a. What is the memory consumption?<br/>
