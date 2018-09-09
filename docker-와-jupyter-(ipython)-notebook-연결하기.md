docker 와 jupyter (ipython) notebook 연결하기

> docker run -it \\ \
 --name container_name \\ \
 -p 8888:8888 \\ \
 --volume="/Users/tevian/dexelop2018/temp/bestbbs/src:/src" \\ \
 img_name \\ \
 bash


`jupyter notebook --ip 0.0.0.0 --no-browser --allow-root`

docker run -it \\ \
 --name example \\ \
 -p 8888:8888 \\ \
 --volume="/Users/tevian/dexelop2018/temp/bestbbs/src:/src" \\ \
 example \\ \
 bash

jupyter notebook --ip 0.0.0.0 --no-browser --allow-root