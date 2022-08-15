## Database
MongoDB

## Collections
### Topics

```python
[    
    {
        "_id": "<MongoDB generated ID>",
        "topic": "<chr: topic in a chapter>",  # example: data structures, data manipulation, OOP, ...         
        "chapter": "<chr: chapter name>", # examples: R, R Shiny, R packaging, CI/CD, ...        
    }
]
```

All topics are unique across the chapters. 

### Questions

```python
[
    {
        "_id": "<MongoDB generated ID>",
        "text": "<chr: question text>",
        "text_type": "<chr: html, plain text, etc.>",
        "level": "<int: question difficulty, weight>",
        "topic_id": "<chr: topic ID>",    
        "answers_type": "<chr: single, multiple or freestyle>",
        "answers": [
            {
                "text": "<chr: answer text>",
                "text_type": "<chr: html, plain text, etc>",
                "is_correct": "<bool: true or false>",
            }
        ]
    }
]
```

### Quizzes

```python
[
    {
        "_id": "<MongoDB generated ID>",
        "name": "<chr: quiz name>"
        "workflow": [
            {
                # optional
                "condition": {
                    # can specify any field from "Questions" collection
                    "topic_id": "<chr: topic ID>",
                    "level": "<int: question difficulty, weight>"
                },
                "amount": "<int: number of questions to take>"
            }
        ]
    }
]
```
