# DESCRIPTION

dct_access_groups exploits DCT /access-groups API to manage Acess Groups on DCT.

# SYNOPSYS

```
dct_access_groups {list,search,view,create,update,delete,tag_create,tag_list,tag_delete,tag_delete_all,add_account,delete_account,add_policy,delete_policy}
 [ARGS]...
              --version
              --help
              --debug
```


## dct_access_groups LIST

Produces json or report list of all Access groups on DCT.


## Examples

```
dct_access_groups list
```



## dct_access_groups SEARCH

Produces a filtered list of an account's information.

## Arguments

```
--filter                        
--format** [json, report]
```

## Examples

```
dct_access_groups search  --filter "SEARCH 'POLICYNAME'"
```



## dct_access_groups CREATE

Creates a new Access Group

## Arguments

```
--name            		Identifier for access group    ** Required        	
--role_id				Role id to be assigned to access group  ** Required 

## Examples

```
dct_access_groups create --name ADMIN_AG --role_id admin
```



## dct_access_groups DELETE

Deletes an Access Group.

## Arguments

```
--id					ID or name of the Access Group
```

## Examples

```
dct_access_groups delete --id 8caa999b-7f20-4115-b17a-6546a2c901c6
or
dct_access_groups delete --id ADMIN_AG
```



## dct_access_groups VIEW

Produces information on a specific Access Group.

## Arguments

```
--id					ID or name of the Access Group
```


## Examples

```
dct_access_groups view --id 8caa999b-7f20-4115-b17a-6546a2c901c6
or
dct_access_groups view --id ADMIN_AG

```



## dct_access_groups UPDATE

Updates the name of the Access Group.

## Arguments

```
--id					ID or name of the Access Group
--name            		New name of the Access Group      	
```

## Examples

```
dct_access_groups update --id ADMIN_AG --name ADMIN_AG1
or
dct_access_groups update --id ea0b28c4-4de1-43af-b125-f952c33bc16b --name ADMIN_AG1 
```



## dct_access_groups TAG_CREATE

Produces a TAG for a specific Access Group.

## Arguments

```
--id					ID or name of the Access Group
--tags					Tags in this format:  [{'key=value' 'key=value'}]
```


## Examples

```
dct_access_groups tag_create --id ADMIN_AG --tags TEST1=VALUE1 TEST2=VALUE2 TEST3=VALUE3
```



## dct_access_groups TAG_DELETE

Deletes a specific TAG for a specific Access Group.

## Arguments

```
--id					ID or name of the Access Group
--key 					Key of existing tag
```


## Examples

```
dct_access_groups tag_delete --id ADMIN_AG --key TEST
or
dct_access_groups tag_delete --id ea0b28c4-4de1-43af-b125-f952c33bc16b --key TEST
```



## dct_access_groups TAG_DELETE_ALL

Deletes all TAGS for a specific Access Group.

## Arguments

```
--id					ID or name of the Access Group
```


## Examples

```
dct_access_groups tag_delete_all --id ADMIN_AG
or
dct_access_groups tag_delete_all --id ea0b28c4-4de1-43af-b125-f952c33bc16b
```



## dct_access_groups ADD_ACCOUNT

Adds an account to an Access Group.

## Arguments

```
--id					ID or name of the Access Group
--account_id 			ID of the account to be added to the Access Group
```

## Examples

```
dct_access_groups add_account --id ADMIN_AG --account_id 4
or
dct_access_groups add_account --id ea0b28c4-4de1-43af-b125-f952c33bc16b --account_id 4
```



## dct_access_groups DELETE_ACCOUNT

Deletes an account to an Access Group.

## Arguments

```
--id					ID or name of the Access Group
--account_id 			ID of the account to be deleted to the Access Group
```

## Examples

```
dct_access_groups delete_account --id ADMIN_AG --account_id 4
or
dct_access_groups delete_account --id ea0b28c4-4de1-43af-b125-f952c33bc16b --account_id 4
```


## dct_access_groups ADD_POLICY

Adds an policy to an Access Group.

## Arguments

```
--id					ID or name of the Access Group
--policy_name 			Name of the policy to be added to the Access Group
--role_id 				Role id to be part of the policy
```

## Examples

```
dct_access_groups add_policy --id ADMIN_AG --policy_name FRISTPOLICY --role_id admin
or
dct_access_groups add_policy --id ea0b28c4-4de1-43af-b125-f952c33bc16b --policy_name FRISTPOLICY --role_id admin
```



## dct_access_groups DELETE_POLICY

Deletes an policy to an Access Group.

## Arguments

```
--id					ID or name of the Access Group
--account_id 			ID or name of the policy to be deleted to the Access Group
```

## Examples

```
dct_access_groups delete_policy --id ADMIN_AG --policy_id SECONDPOLICY 
or
dct_access_groups delete_policy --id ea0b28c4-4de1-43af-b125-f952c33bc16b  --policy_id 8caa999b-7f20-4115-b17a-6546a2c901c6 
```
