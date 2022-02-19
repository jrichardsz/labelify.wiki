On aws ec2, at the instance creation there is an option to add a script to be executed automatically when instance is ready

The following script, install docker, clone the repository and start it using docker-compose

```
#!/bin/bash
curl https://gist.githubusercontent.com/jrichardsz/cf8fcec5f652a0cca432120c15d8595f/raw/0a0b6b18151d24ca4e248c2403fc55311763b720/docker_docker_compose_oneclick_install.sh -o /home/ubuntu/docker_install.sh
chmod +x /home/ubuntu/docker_install.sh
bash /home/ubuntu/docker_install.sh

curl https://gist.githubusercontent.com/jrichardsz/521c96b6f9880f6d3ab7bca22c44a231/raw/22b2ebe8da6846adc4170acbcc68300b8a72edc7/one_click_install.sh -o /home/ubuntu/one_click_install.sh
chmod +x /home/ubuntu/one_click_install.sh
bash /home/ubuntu/one_click_install.sh

bash /home/ubuntu/one_click_install.sh > /home/ubuntu/one_click_install.log
```

Here the individual gists:

- https://gist.github.com/jrichardsz/cf8fcec5f652a0cca432120c15d8595f#file-docker_docker_compose_oneclick_install-sh
- https://gist.github.com/jrichardsz/521c96b6f9880f6d3ab7bca22c44a231#file-one_click_install-sh

## manually steps

- start the c2 instance creation: ubuntu 18, t2-micro, etc
- in the **Step 3: Configure Instance Details** paste the previous script
  ![image](https://user-images.githubusercontent.com/3322836/154804923-a7f78d80-80a2-4d47-aead-03d4fdfcb1ab.png)
- then next next and wait until the linux is ready
- open the 80 port : https://stackoverflow.com/a/10454688/3957754
- that's all, open the web using the Public IPv4 DNS. Something like this:
  - http://ec2-aaa-bbb-ccc.compute-1.amazonaws.com 
- note the **http://** instead **https://**