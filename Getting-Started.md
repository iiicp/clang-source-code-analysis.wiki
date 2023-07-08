1.  You should install docker, see: https://docs.docker.com/engine/install

2. You can pull this docker image
    ```
    docker pull iiicp123/clangllvm
    ```

3. And Then
   ```
   docker run -itd -p 4567:22 --name clang_docker -v /home/ubuntu/download:/share -d iiicp123/clangllvm:2.6 /bin/zsh
   ```
4. You can get the container id by running the command 
   ```
   docker ps
   ``` 
5. Through the container id, enter the inside of the container 
   ```
   docker exec -it "container id" /bin/zsh
   ``` 
6. Go to the /home directory and you can see that clang1.0 has been built 
    ```
    cd /home/llvm2.6
    ```

7. Start the ssh service and access it through vscode 
    ```
    /etc/init.d/ssh restart
    ``` 
8. Use VSCode visit docker container 