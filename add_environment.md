# DESCRIPTION

add_environment - Attempts to create an environment using an existing one, on the same project.

## add_environment
```
add_environment
              --env_name 
              --desc
              --project_name 
              --email
              --blueprint_name
```
## Arguments

```
--env_name         -> Name of the new environment 
--desc             -> Description of the Environment name ( which will have the Features present on the env )
--project_name     -> Name of the Project where the source environment to copy from exists and the new environemnt will be created.
--email            -> Email of the requestor, will be used to warn the user
--blueprint_name   -> Name of the Blueprint where the source environment exists.
```

## Examples

```
add_environment --env_name "Test Env" --desc "Test env 1" --project_name "Delphix Core Managed Demos" --blueprint_name "Standard Demo - Core Datasources" --email "xxxxxx.xxxxxx@delphix.com"
```

## Output
### If okay
```
add_environment --env_name "Test Env" --desc "Test env 1" --project_name "Delphix Core Managed Demos" --blueprint_name "Standard Demo - Core Datasources" --email "xxxxxx.xxxxxx@delphix.com"
Waiting for order to  CREATE  to complete for Environment  Test Env
Action of  CREATE  for new Environment  Test Env  is completed! 
```

### If not okay
```
add_environment --env_name "Test Env" --desc "Test env 1" --project_name "Delphix Core Managed Demos" --blueprint_name "Standard Demo - Core Datasources" --email "xxxxxx.xxxxxx@delphix.com"
Environment creation failed!
```

