1. trigger pipeline by pushing to the master
2. artifacts are loaded from the repository and passes to the next stage
3. get artifacts and start project build using buildcpec.yml configuration
    1. restore nuget packages
    2. build solution
    3. publish into "build_output" folder
    4. copy aws-windows-deployment-manifest.json into "build_output"
    5. pass artifacts to the next stage
4. aws beanstalk build using an archive with project and appropriate configuration from aws-windows-deployment-manifest.json