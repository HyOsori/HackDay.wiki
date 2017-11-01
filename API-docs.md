Welcome to the Osori-HackDay wiki!

## Login

* method: ***FORM-POST***

* path: `/login`

* send parameter
    ```
    "name": (string)
    ```

* response

-> redirection

## Repository 현황

* method: ***GET***

* path: `/repo`

* response
    ```
    [(Repository0), (Repository1), ...]
    ```
        
        // Repository

            ```javascript
            {
                "name": (string), // repository name
                "link": (string),  // repository link
                "repo_size": (number), // repository size (unit KB)
                "star": (number),  // repository star count
                "users": [(Contributor0), (Contributor1), ...]
                        // repository contributors .. - contributor 객체는 밑에 정의 됨
            }
            ```

        // Contributor

            ```javascript
            {
                "name": (string),  // contributor name
                "commit_count": (number),  // contributor commit count on this repository
                "link": (string),  // contributor profile link
            }
            ```
