username = emgran
reponame = treeppl-miking
baseline_image = mikinglang/baseline:v8-debian12.6-linux-amd64

# Which branch
miking_branch = PR            

# Which specific commit on that branch
miking_commit = 7bbb53f37fa3750c1e00f2176844250a1b394ef8

remote = https://github.com/ThimotheeV/miking.git
baseline_image = mikinglang/baseline:v8-debian12.6-linux-amd64

build:
	docker buildx build \
		--platform=linux/amd64 \
		--load \
		--tag ${USERNAME}/${REPO}:${TAG} \
	 	--build-arg BASELINE_IMAGE=${BASELINE_IMAGE} \
		--build-arg MIKING_GIT_REMOTE=${REMOTE} \
		--build-arg MIKING_GIT_BRANCH=${MIKING_BRANCH} \
		--build-arg MIKING_GIT_COMMIT=${MIKING_COMMIT} \
		--no-cache \
		.
	# optional: docker push $(USERNAME)/$(REPO):${TAG}

latest:
	$(MAKE) build \
		USERNAME=$(username) \
		REPO=$(reponame) \
		TAG=$(miking_commit) \
		BASELINE_IMAGE=$(baseline_image) \
		MIKING_BRANCH=$(miking_branch) \
		MIKING_COMMIT=$(miking_commit) \
		REMOTE=$(remote)