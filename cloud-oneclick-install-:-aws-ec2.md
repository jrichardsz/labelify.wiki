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
