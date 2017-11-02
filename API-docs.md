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

## 공지사항

* method: ***websocket***

* path: `/notice`

* only receive ...

```
{
    "title": (string)
    "message": (string)
    "auth": (string) // 이건 서버가 무분별한 공지를 하지 않기 위해 만든 auth key 를 넣으면 되
}
```
