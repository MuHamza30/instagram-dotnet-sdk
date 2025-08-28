# Relationships

Relationships to other users outgoing and incoming

```csharp
RelationshipsController relationshipsController = client.RelationshipsController;
```

## Class Name

`RelationshipsController`

## Methods

* [List the Users Who Have Requested This User S Permission to Follow](../../doc/controllers/relationships.md#list-the-users-who-have-requested-this-user-s-permission-to-follow)
* [Get the List of Users This User Is Followed By](../../doc/controllers/relationships.md#get-the-list-of-users-this-user-is-followed-by)
* [Get the List of Users This User Follows](../../doc/controllers/relationships.md#get-the-list-of-users-this-user-follows)
* [Get Information About a Relationship to Another User](../../doc/controllers/relationships.md#get-information-about-a-relationship-to-another-user)
* [Modify the Relationship Between the Current User and the Target User](../../doc/controllers/relationships.md#modify-the-relationship-between-the-current-user-and-the-target-user)


# List the Users Who Have Requested This User S Permission to Follow

List the users who have requested this user's permission to follow.

```csharp
ListTheUsersWhoHaveRequestedThisUserSPermissionToFollowAsync()
```

## Requires scope

### instagram_auth

`follower_list`

## Response Type

[`Task<Models.UsersInfoResponse>`](../../doc/models/users-info-response.md)

## Example Usage

```csharp
try
{
    UsersInfoResponse result = await relationshipsController.ListTheUsersWhoHaveRequestedThisUserSPermissionToFollowAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Get the List of Users This User Is Followed By

Get the list of users this user is followed by. To get users followed by the owner of the access token, you
can use **self** instead of the `user-id`.

```csharp
GetTheListOfUsersThisUserIsFollowedByAsync(
    string userId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userId` | `string` | Template, Required | The ID of a user, or **self** to retrieve information about authenticated user. |

## Requires scope

### instagram_auth

`follower_list`

## Response Type

[`Task<Models.UsersPagingResponse>`](../../doc/models/users-paging-response.md)

## Example Usage

```csharp
string userId = "user-id8";
try
{
    UsersPagingResponse result = await relationshipsController.GetTheListOfUsersThisUserIsFollowedByAsync(userId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Get the List of Users This User Follows

Get the list of users this user follows. To get follows of the owner of the access token, you can use **self**
instead of the `user-id`.

```csharp
GetTheListOfUsersThisUserFollowsAsync(
    string userId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userId` | `string` | Template, Required | The ID of a user, or **self** to retrieve information about authenticated user. |

## Requires scope

### instagram_auth

`follower_list`

## Response Type

[`Task<Models.UsersPagingResponse>`](../../doc/models/users-paging-response.md)

## Example Usage

```csharp
string userId = "user-id8";
try
{
    UsersPagingResponse result = await relationshipsController.GetTheListOfUsersThisUserFollowsAsync(userId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Get Information About a Relationship to Another User

Get information about a relationship to another user.

```csharp
GetInformationAboutARelationshipToAnotherUserAsync(
    string userId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userId` | `string` | Template, Required | The ID of a user to get information about. |

## Requires scope

### instagram_auth

`follower_list`

## Response Type

[`Task<Models.RelationshipResponse>`](../../doc/models/relationship-response.md)

## Example Usage

```csharp
string userId = "user-id8";
try
{
    RelationshipResponse result = await relationshipsController.GetInformationAboutARelationshipToAnotherUserAsync(userId);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Modify the Relationship Between the Current User and the Target User

Modify the relationship between the current user and the target user.

```csharp
ModifyTheRelationshipBetweenTheCurrentUserAndTheTargetUserAsync(
    string userId,
    Models.ActionEnum action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userId` | `string` | Template, Required | The ID of the target user. |
| `action` | [`ActionEnum`](../../doc/models/action-enum.md) | Query, Required | Type of action to apply for relationship with the user. |

## Requires scope

### instagram_auth

`relationships`

## Response Type

[`Task<Models.RelationshipPostResponse>`](../../doc/models/relationship-post-response.md)

## Example Usage

```csharp
string userId = "user-id8";
ActionEnum action = ActionEnum.Follow;
try
{
    RelationshipPostResponse result = await relationshipsController.ModifyTheRelationshipBetweenTheCurrentUserAndTheTargetUserAsync(
        userId,
        action
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

