###restart instance
*fontend sends*:
```
{
  container_serial: 'aabbccddd',
  user_name: 'xxx'
}
```
*backend sends*:
```
{
  code: 'ok',
  message: 'restart successful',
  container_serial: 'aaabbbcccddd'
}
```