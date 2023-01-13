## Objectives
* Setting up the student GitHub repository
* Preparing the student wiki page and getting familiar with its use
* Learning docker as a tool for bioinformatics and setting it up for use

## Time management:
**Time estimated**: 1h, **taken**: 2h.

**Start date**: 2023-01-10, **End date**:  2023-01-10.

***

## Procedure and Results
### Docker Download and Setup
Procedure following [Steipe B and Isserlin R](https://bcb420-2023.github.io/R_basics/index.html#r_docker).
* Download [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)
> Error: Docker Desktop fails to start\
> Solution: restart the device and restart Docker Desktop from the background
* Test Docker installation by running `docker run hello-world` --> Docker installed correctly
* Navigate to the file storage directory for the course
`C:\Users\kirin\OneDrive - University of Toronto\Desktop\bcb420_code`
* Pull image from `risserlin/bcb420-base-image:winter2023`
> Error: the original command provided in the [guide](https://bcb420-2023.github.io/R_basics/index.html#windows) does not run. Terminal gives error message `docker: invalid reference format.`\
> Solution: rather, run the following command: `docker run -e PASSWORD=changeit -v ${pwd}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023`

### Running Docker
* Open a web browser and type localhost:8787
* Enter: Username: rstudio; Password: changeit
> Here we used the default password without changing it
* Set the appearance of the RStudio GUI under Tools -> Global Option

### Testing file saving location, i.e. Volume
* Created an empty R Notebook under `Test Run R Notebook`
* Save the notebook under `./projects`
* The './project' directory mirrors the current working directory in the Windows file system: `C:\Users\kirin\OneDrive - University of Toronto\Desktop\bcb420_code`, and an HTML and an rmd file have been saved in the local drive.

## Conclusion

## Outlook

## References
Steipe B. and Isserlin R. (2023) R - Basics. https://bcb420-2023.github.io/R_basics/index.html