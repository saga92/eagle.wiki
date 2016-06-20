###restart instance
*fontend sends*:
```
request_url: /restart_ins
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