### Setup http-server
![](https://github.com/weikangong/CG3002/blob/master/images/http-server.jpg)
1. Open windows terminal
2. Run `http-server`
> If http-server command not found, you need to install it:
> 1. Ensure you have npm, else google how to install
> 2. npm -g install http-server
3. Take note of the IP ADDRESS and PORT, DO NOT use localhost i.e. 127.0.0.1

### Setup evaluation server
![](https://github.com/weikangong/CG3002/blob/master/images/evaluation-server.jpg)
1. Open windows terminal
2. cd into comms folder
3. Run `python final_eval_server_5moves.py <IP ADDRESS> <PORT>`, IP ADDRESS and PORT comes from http-server
4. A new window showing the move should pop up