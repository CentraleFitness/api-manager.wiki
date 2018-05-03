Welcome to the api-manager wiki!

# Established routes

## /list  
Method: GET  
Return:  
```python
[  
    [Name, Lat, Lon],  
    ...
]
```

## /notification  
Method: POST  
Body:
* city
* email  

Return:  
```python
# Success  
{
    'status': 'ok'
}
# Fail
{
    'status': 'ko',
    'reason': 'does not meet requirements'
}
```

## /newsletter  
Method: POST  
Body:
* firstname  
* lastname  
* email  

Return:  
```python
# Success  
{
    'status': 'ok'
}
# Fail
{
    'status': 'ko',
    'reason': 'does not meet requirements'
}
```

