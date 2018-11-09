### Installation
Just download a [jar file](https://github.com/totallytot/atlassian-rest-api-tool/blob/master/out/artifacts/atlassian_rest_api_tool_jar/atlassian-rest-api-tool.jar).

***

### Configuration
Open atlassian-rest-api-tool.jar and update config.properties file with your credentials and a file path for input data.

***

### Available commands:
* -help - shows help;
* -version - shows actual version of the tool;
* crowd [Base URL] -cu - creates active users based on input data. Input format: username,password,first,last,email. One user per line;
* crowd [Base URL] -ug [Group] - updates group membership based on input data. Input format: username. One user per line;
* jira [Base URL] -r - generates resolutions report. The output is xlsx file located in the same dir as jar file;
* jira [Base URL] -it - generates issue types report. The output is xlsx file located in the same dir as jar file;
* jira [Base URL] -cf - generates custom fields report. The output is xlsx file located in the  same dir as jar file;
* jira [Base URL] -ws - generates workflow statuses report. The output is xlsx file located in the same dir as jar file;
* jira [Base URL] -rws - removes workflow schemes based on input data. Input format: Workflow scheme ids. One id per line;
* jirac [Base URL] -uv id - updates version picker field based on input data. Input format: issuekey,value1,value2. One issue key per line

***

### Example of usage:
* java -jar atlassian-rest-api-tool.jar -version
* java -jar atlassian-rest-api-tool.jar jira http://localhost:8090 -it
* java -jar atlassian-rest-api-tool.jar crowd http://localhost:8095/crowd -cu
* java -jar atlassian-rest-api-tool.jar jirac https://vivivi.atlassian.net -uv 10030
