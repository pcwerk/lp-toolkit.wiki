References [Build not successful #2](https://github.com/pcwerk/lp-toolkit/issues/2) & [Need build instructions for Docker #3](https://github.com/pcwerk/lp-toolkit/issues/3) & [Basic Front-End UI #9](https://github.com/pcwerk/lp-toolkit/issues/9)
# [Build not successful #2](https://github.com/pcwerk/lp-toolkit/issues/2)
[pcwerk](https://github.com/pcwerk) : 
> @shant01 seems like build has an issue
> ![image](https://github.com/pcwerk/lp-toolkit/assets/64550798/fc2acd8f-a0be-4bfd-b205-4d3efee0c658)

[pcwerk](https://github.com/pcwerk) : 
> Was able to run within Docker.
> ![image](https://github.com/pcwerk/lp-toolkit/assets/64550798/b3984d50-6fe1-4008-9999-66cd67393a10)  
> So it might be my environment. Regardless, we need documentation and/or check to see why the build error message when not running in docker is shown.

[shant01](https://github.com/shant01) : 
> Run 'npm install' before running npm start

[johnjtran](https://github.com/johnjtran) : 
> @Irha1520 please set up documentation in wiki then close this ticket.

[deep06bhakta](https://github.com/deep06bhakta) : 
> Documented wiki  
> Related to https://github.com/pcwerk/lp-toolkit/issues/9

# [Need build instructions for Docker #3](https://github.com/pcwerk/lp-toolkit/issues/3)
[pcwerk](https://github.com/pcwerk) : 
> It's not clear that the README.md contains docker instruction

[pcwerk](https://github.com/pcwerk) : 
> **build image**  ```docker build -t lp-toolkit:v1 .```
> ![image](https://github.com/pcwerk/lp-toolkit/assets/64550798/60baac3c-1c25-4a98-b71a-37e50869187b)  
> **run image**   ```docker run -p 3000:3000 --rm lp-toolkit:v1                   main*```
> ![image](https://github.com/pcwerk/lp-toolkit/assets/64550798/6f238e52-0077-498a-827e-3952d0784a11)

[shant01](https://github.com/shant01):
> Update frontend, backend and top-level README.md files with proper instructions

[pcwerk](https://github.com/pcwerk): 
> @Irha1520 are we good to close this ticket?

[Irha1520](https://github.com/Irha1520): 
> updated docker instructions in the `README.md` fiies


# [Basic Front-End UI #9](https://github.com/pcwerk/lp-toolkit/issues/9)

[deep06bhakta](https://github.com/deep06bhakta):
> ## Requirements
> *  Show input box and respond after submit click @shant01
> *  ~Build instruction @Irha1520~
> *  Test or validate front end functionality @dsant2119
> *  Document into wiki @Irha1520

[deep06bhakta](https://github.com/deep06bhakta) : 
> [Build not successful #2](https://github.com/pcwerk/lp-toolkit/issues/2)

[deep06bhakta](https://github.com/deep06bhakta) :
> @shant01 Please document docker instructions see [#3](https://github.com/pcwerk/lp-toolkit/issues/3)

[dsant2119](https://github.com/dsant2119) : 
> Testing: Frontend functionality working. Input box takes input and spits it back out to you.
> ![image](https://github.com/pcwerk/lp-toolkit/assets/64550798/bb516e14-0145-4588-9edb-74dd37c89501)

