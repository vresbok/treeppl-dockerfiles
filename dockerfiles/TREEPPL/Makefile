username = emgran
reponame = treeppl

# The Miking-DPPL image 
miking_dppl_repo   = emgran/treeppl-miking-dppl
miking_dppl_commit = 96b5937dc7040e3a50c0631be586160e59cb47b8
miking_dppl_image  = ${miking_dppl_repo}:${miking_dppl_commit}

# Which miking-dppl branch + commit to build
treeppl_branch      = Distrib
treeppl_base_commit = 48f3163fcfd79de207ad7b612bd19de1abe5207e

# treeppl git repo
remote = https://github.com/ThimotheeV/treeppl.git 

# Build a docker image of TreePPL
build:
	docker buildx build \
		--platform=linux/amd64 \
		--load \
		--tag ${USERNAME}/${REPO}:${TAG} \
	 	--build-arg MIKING_DPPL_IMAGE=${MIKING_DPPL_IMAGE} \
		--build-arg TREEPPL_GIT_REMOTE=${REMOTE} \
		--build-arg TREEPPL_GIT_BRANCH=${TREEPPL_GIT_BRANCH} \
		--build-arg TREEPPL_GIT_COMMIT=${TREEPPL_GIT_COMMIT} \
		--no-cache \
		.
	docker push $(USERNAME)/$(REPO):${TAG}

latest:
	$(MAKE) build \
		USERNAME=$(username) \
		REPO=$(reponame) \
		TAG=$(treeppl_base_commit) \
		MIKING_DPPL_IMAGE=$(miking_dppl_image) \
		TREEPPL_GIT_BRANCH=$(treeppl_branch) \
		TREEPPL_GIT_COMMIT=$(treeppl_base_commit) \
		REMOTE=$(remote)

