# Docker
By request, we provided basic docker-integration, so all you need to do to get a working copy ready at localhost:8080 is

    # clone git
    git clone https://github.com/fraunhoferfokus/particity.git
    cd particity
    # build
    docker build -t particity-head ./
    # run
    docker run -it -p 8080:8080 particity-head

Results may vary. For a reproducible and stable state make sure to rather clone a specific tag.
  
Side-note: For a one-time showcase this is a huge overhead by means of download size and deployment time. The docker build will download the base image, fetch the current liferay and mavenize the project (=fetch liferay again), which will end up as a rather big image (~2.6GB).