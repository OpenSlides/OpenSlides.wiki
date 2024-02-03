1. Install [act](https://github.com/nektos/act)
2. Install `docker` and `docker-compose` ([Install docker-compose](https://docs.docker.com/compose/install/)) as the first step in your workflow (after the `uses`-clause) by:
```yml
      - name: Install software
        run: |
          sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
          chmod +x /usr/local/bin/docker-compose
          sudo apt-get install -y moby-cli
```
3. Run the workflow for your preferred event, you want to test (for example: `act` or `act push` for
   a "push"-event). See also: [act#example-commands](https://github.com/nektos/act#example-commands)
