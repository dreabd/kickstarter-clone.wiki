# Feature Branch: Project
* Logged in users can CREATE a project
* Owners can update and delete their projects
* All users can view projects BUT can not do the following AND will be redirected to login / sign up :
  - Like
  - Save
  - Back
  - Comment

# Models needed
* Users
* Projects
* Category
* Fundings
* Comments
* Rewards

# Endpoints needed:

## Get All Projects
* Method: GET
* URL: /api/projects
* Body: none

* Successful Response

* Status Code: 200

* Headers:
    * Content-Type: application/json

* Body:
    ```json
    {
        "Projects": [
            {
            "id": 1
            "project_name": "Turtle Real Estate",
            "previewImage": "Image.url",
            "created_by": "Turtle the Cat",
            "description": "My name is turtle and I am a real estate agent...",
            "category": "Business",
            "money_goal": 2000,
            "location": "Colorado",
            "money_pledged": 394,
            "percent_of_goal": .197,
            "number_of_backers": 20,
            "time_left": 30,

            }
        ]
    }
    ```

### Notes on some of the Keys:
* "money_pledged": add amount_donated in FUNDINGS table for project_id and return
* "number_of_backers": query FUNDINGS table for number users associated with project_id
* "percent_of_goal": divide money_pledged by money_goal(PROJECTS) * 100
*  "time_left": end_date_at(PROJECTS) and current date difference in days
* "created_by": firstName lastName from USERS table
* "category": grab type from CATEGORY table

## Get All Projects created by Current User

* Method: GET
* URL: /api/projects/current
* Body: none

#### Successful Response:

* Status Code: 200

#### Headers:
* Content-Type: application/json

#### Body:
```json
{
    "Projects": [
        {
            "id":
            "project_name":
            "previewImage":
            "description":
            "category":
            "money_goal":
            "location":
            "money_pledged":
            "percent_of_goal":
            "number_of_backers":
            "time_left":
        }
    ]
}
```

## Get Projects Details from ID
Returns a Project based on Project ID
* Method: GET
* URL: /api/projects/<int:project_id>
* Body: none

```json
{
    "id":
    "project_name":
    "previewImage":
    "description":
    "category":
    "location":
    "money_goal":
    "story":
    "money_pledged":
    "percent_of_goal":
    "number_of_backers":
    "time_left":
    "Comments":[
        {
            "id":1
            "user_id": 1
            "project_id": 1
            "comment": "I am a comment"
        },
        {
            "id":2
            "user_id": 2
            "project_id": 1
            "comment": "I am a comment too"
        },
    ]
    "User":{
        "firstName": "John",
        "lastName": "Doe",
        "bio": "My name is John Doe and I am from Kansas looking to..."
    }
}
```

* Error Response: Could Not Find a Project with that ID
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
    ```json
    {
        "message": "Project could not be found"
    }
    ```



## POST a New Project
Creates and returns a New Project
* Method: Post
* URL: /api/projects
* Headers:
    * Content-Type: application/json

* Body:
    ```json
    {
        "project_name": "Cloud Space",
        "description": "Cloud Space is a new piece of technology that allows you to live on top of clouds in the sky without falling",
        "category_id":2,
        "money_goal":100000,
        "location":"California",
        "story":"Land space is fleeting as our population continues to grow, we found a solution for you",
        "project_image":"image.url",
        "end_date_at":"12/15/2023",
        "reward_name":"Cloud Real Estate",
        "reward_amount":5000,
        "reward_description":"Your own cloud.",
    }
    ```

* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
    ```json
    {
        "Project":
        {
        "id": 2,
        "project_name": "Cloud Space",
        "description": "Cloud Space is a new piece of technology that allows you to live on top of clouds in the sky without falling",
        "category_id":2,
        "money_goal":100000,
        "location":"California",
        "story":"Land space is fleeting as our population continues to grow, we found a solution for you",
        "project_image":"image.url",
        "end_date_at":"12/15/2023",
        "created_at":"Today's Date",
        "reward_name":"Cloud Real Estate",
        "reward_amount":5000,
        "reward_description":"Your own cloud.",
        }
    }
    ```
* Error Response: Body Validation Error
    * Status Code: 400
    * Headers:
        * Content-Type: application.json
    * Body:
    ```json
    {
        "message": "Bad Request",
        "errors": {
            "project_name": "Project_Name is Required",
            "description": "Description is Required",
            "category_id": "Category is Required",
            "money_goal": "Money Goal is Required or Money Goal is not Valid",
            "location": "Location is Required",
            "story": "Story is Required or invalid",
            "project_image": "Project Image is Required or Invalid",
            "end_date_at": "End Date is Required or Invalid(Can not be before today)",
            "reward_name": "Reward Name is invalid",
            "reward_amount": "Reward amount is invalid",
            "reward_description": "Reward Description is invalid",
        }
    }
    ```



## PUT / PATCH a project
Updates and Returns an existing Project
* Project must belong to the current user
* Request
    * Method PUT/PATCH
    * URL: /api/projects/:projectId
    * Headers:
        * Content-Type: application/json
    * Body:
    ```json
    {
        "Project":{
            "id": 2,
            "project_name": "Cloud Space",
            "description": "Cloud Space is a new piece of technology that allows you to live on top of clouds in the sky without falling",
            "category_id":2,
            "money_goal":100000,
            "location":"California",
            "story":"Land space is fleeting as our population continues to grow, we found a solution for you",
            "project_image":"image.url",
            "end_date_at":"12/15/2023",
            "created_at":"Today's Date",
            "reward_name":"Cloud Real Estate",
            "reward_amount":5000,
            "reward_description":"Your own cloud.",
        }
    }
    ```

* Error Response: Body Validation Error
    * Status Code: 400
    * Headers:
        * Content-Type: application.json
    * Body:
    ```json
    {
        "message": "Bad Request",
        "errors": {
            "project_name": "Project_Name is Required",
            "description": "Description is Required",
            "category_id": "Category is Required",
            "money_goal": "Money Goal is Required or Money Goal is not Valid",
            "location": "Location is Required",
            "story": "Story is Required or invalid",
            "project_image": "Project Image is Required or Invalid",
            "end_date_at": "End Date is Required or Invalid(Can not be before today)",
            "reward_name": "Reward Name is invalid",
            "reward_amount": "Reward amount is invalid",
            "reward_description": "Reward Description is invalid",
        }
    }

## DELETE a Project
Could only DELETE a projects that are LIVE
* Current User Must OWN that current project
* Request:
    * Method: DELETE
    * URL: /api/project/:projectId
    * Body: None
* Successful Response:
    * Status Code: 200
    * Headers:
        ```json
        {
            "message": "Successfully deleted"
        }
        ```
* Error Response: Could not find a project with that id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
    ```json
    {
        "message": "Project could not be found"
    }
    ```
* Error Response: Can not delete a project that you do not own
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
    ```json
    {
        "message": "User does not have access to delete this site."
    }
    ```

## GET All Comments
## GET User Comments
## POST New Comment
## PUT / PATCH a Comment
## DELETE a Comment
#

# Templates needed

# Wireframes
