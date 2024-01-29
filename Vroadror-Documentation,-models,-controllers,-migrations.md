
# Introduction
This documentation provides an overview of the models, controllers, and migrations used in the project. It aims to help developers understand the structure and functionality of different components.

# Models
## User
- Attributes:
  - user_name (string)
  - user_email (string)
  - user_password (string)
- Associations:
  - ratings
  - congratulations
  - goals
  - tasks
  - jwt_denylists

## Difficulty
- Attributes:
  - level (integer)

## Category
- Attributes:
  - category_description (string)

## Advance
- Attributes:
  - death_line (datetime)
  - current_progress (float)

## Rating
- Attributes:
  - puntuation (integer)

## Goal
- Attributes:
  - goal_name (string)
- Associations:
  - user
  - advance
  - difficulty

## JwtDenylist
- Attributes:
  - jti (string)
  - exp (datetime)
- Associations:
  - user

## Task
- Attributes:
  - task_name (integer)
  - task_description (string)
- Associations:
  - user
  - goal
  - difficulty

## Subtask
- Attributes:
  - subtask_description (integer)
- Associations:
  - task

## Congratulation
- Attributes:
  - congratulation_descript (string)
- Associations:
  - user

# Controllers
## UsersController
...

## DifficultiesController
...

## CategoriesController
...

## AdvancesController
...

## RatingsController
...

## GoalsController
...

## JwtDenylistsController
...

## TasksController
...

## SubtasksController
...

## CongratulationsController
...

# Migrations
...

# Devise
The project uses Devise for user authentication.

## User Model with Devise
...

## JwtDenylist Model with Devise
...

# Database Migration
To apply the database migrations, run the following command:
```bash
rails db:migrate


























