username = danielssonerik
reponame = treeppl
miking_dppl_repo = danielssonerik/treeppl-miking-dppl

# Build a docker image of the TreePPL compiler
build:
	docker build  \
		--tag ${USERNAME}/${REPO}:${TAG} \
	 	--build-arg MIKING_DPPL_IMAGE=${MIKING_DPPL_IMAGE} \
		--build-arg TREEPPL_GIT_REMOTE=${REMOTE} \
		--build-arg TREEPPL_GIT_COMMIT=${TREEPPL_REVISION} \
		--no-cache\
		.
	docker push $(USERNAME)/$(REPO):${TAG}

# Install the base version of TreePPL
# Tag it with the commit sha used when building 
treeppl_base_commit = main
remote = https://github.com/treeppl/treeppl.git
miking_dppl_commit = master
miking_dppl_image = ${miking_dppl_repo}:${miking_dppl_commit}

latest:
	echo $(miking_dppl_image)
	$(MAKE) build \
		USERNAME=$(username) \
		REPO=$(reponame) \
		TAG=$(treeppl_base_commit) \
		MIKING_DPPL_IMAGE=$(miking_dppl_image) \
		TREEPPL_REVISION=$(treeppl_base_commit) \
		REMOTE=$(remote)

