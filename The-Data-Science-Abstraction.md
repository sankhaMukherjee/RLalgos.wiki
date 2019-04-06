The function form is what empowers the user in generating various tests, and deploying them quickly. The most important of the functional forms revolves around the idea of `modules`. These are *functionally independent* units of code that should be executed at any one time. Examples of such functional abstractions are:

- downloading data
- cleaning data
- Database ETL for a particular task
- training a particular model
- visualizing the results of a particular model
- plotting comparative results of many models
- generating graphs for reports

Notice that not only are these tasks independent, they are typically something that you would not want to repeat every single time you run a particular program. 