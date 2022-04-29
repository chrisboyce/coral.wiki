All project environments should be isolated and have automated toolchain setup

Best way to do this?

Docker containers seems the most viable, but we don't want people having to write Dockerfiles. A plugin for a particular package manager should define how a dockerfile should be generated based on the package manager config. The project config probably doesn't have all the information we need....

Can we use WASM binaries?

Can we use nixery or nix package manager somehow?

GPU will likely be an issue with most solutions, using GPU in docker is well defined now, but not sure about the rest