# CircleCI breakdown
## config file
### orbs
allows to setup different tools/cli's
### jobs
- creates the workflow of the build (i.e. install required dependencies to image
- run the different deployment steps

![Config file](https://user-images.githubusercontent.com/14042720/142244222-c65582e9-8987-4fe0-bfca-1f8f4bc77cea.PNG)

## using environment variables
### setting up in Circle CI
- used for API keys, passwords, etc.
![Environment Variables](https://user-images.githubusercontent.com/14042720/142245781-536a178f-50a5-4603-9bd6-cb3d6693f9e9.PNG)

### using environment variables into cloud server
![using env variables](https://user-images.githubusercontent.com/14042720/142246144-edd785fa-625e-4667-96f4-1bcf539a5b76.PNG)

### viewing deployment status
- Able to only deploy on specific branches
![Branch flow](https://user-images.githubusercontent.com/14042720/142246533-5fdcde97-620f-42ab-b14a-0221df810795.PNG)


