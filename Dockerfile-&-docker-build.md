
# Dockerfile Synatx notes
- [ENTRYPOINT和CMD的区别](https://zhuanlan.zhihu.com/p/30555962)
- [ARG和ENV的区别](https://refine.dev/blog/docker-build-args-and-env-vars/)
  - `ARG` parameters are applied only during the docker image building process
  - You can pass `ENV` variables not only during the image building but also at runtime when your containers are running
  - [`ARG` can be set during the image build with `--build-arg`](https://vsupalov.com/docker-build-pass-environment-variables/)

[build-arg document](https://docs.docker.com/engine/reference/commandline/build/#set-build-time-variables---build-arg)
