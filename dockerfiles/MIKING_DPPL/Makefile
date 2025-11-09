username    = emgran
reponame    = treeppl-miking-dppl

# The Miking image 
miking_repo   = emgran/treeppl-miking
miking_commit = 7bbb53f37fa3750c1e00f2176844250a1b394ef8
miking_image  = ${miking_repo}:${miking_commit}

# Which miking-dppl branch + commit to build
miking_dppl_branch      = Chi2
miking_dppl_base_commit = 96b5937dc7040e3a50c0631be586160e59cb47b8

# miking-dppl git repo
remote = https://github.com/ThimotheeV/miking-dppl-PR.git

# Build a docker image of the Miking DPPL compiler
build:
	docker buildx build \
		--platform=linux/amd64 \
		--load \
		--tag ${USERNAME}/${REPO}:${TAG} \
	 	--build-arg MIKING_IMAGE=${MIKING_IMAGE} \
		--build-arg MIKING_DPPL_GIT_REMOTE=${REMOTE} \
		--build-arg MIKING_DPPL_GIT_BRANCH=${MIKING_DPPL_BRANCH} \
		--build-arg MIKING_DPPL_GIT_COMMIT=${MIKING_DPPL_COMMIT} \
		--no-cache \
		.
	docker push $(USERNAME)/$(REPO):${TAG}

latest:
	$(MAKE) build \
		USERNAME=$(username) \
		REPO=$(reponame) \
		TAG=$(miking_dppl_base_commit) \
		MIKING_IMAGE=$(miking_image) \
		MIKING_DPPL_BRANCH=$(miking_dppl_branch) \
		MIKING_DPPL_COMMIT=$(miking_dppl_base_commit) \
		REMOTE=$(remote)
