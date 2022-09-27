# Project design guide/software development roadmap
The [project design guide](https://the-turing-way.netlify.app/project-design/project-design.html) from the Turing way project provides best practices and guidance for the planning and development aspects of a research software project. 

# Collaborative software development with Git 
Collaborative software development on GitHub/GitLab to release the software can benefit from a structured approach. 

## Git branching model 
Several git branching models and strategies are used in research software development. To choose a branching model that is suitable for your project, the following considerations need to be discussed: 
* How many people are contributing to the code base? 
* How frequently do you plan to release a new version of the software? 
* How long would you like to maintain and support the older versions of the software? 

For larger projects that require a structured (and more strict) approach that reduces conflicts and improves maintainability, we would recommend adopting [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/). For smaller projects with fewer contributors, the suggested model from [GitHub](https://docs.github.com/en/get-started/quickstart/github-flow) will be sufficient.  
* Code Refinery – [Branch design lesson](https://coderefinery.github.io/git-branch-design/) 

## Collaborating on GitHub/GitLab 
Adopting a branching method is part of a broader effort to improve collaborative software development. We include the following references to improve software collaboration: 
* The Turing Way – [Guide for Collaboration](https://the-turing-way.netlify.app/collaboration/collaboration.html)  
* Code Refinery – [Collaborative distributed version control](https://coderefinery.github.io/git-collaborative/) 

## Information for new developers 
* Include a clear [contributing guidelines](https://guide.esciencecenter.nl/#/best_practices/documentation?id=contribution-guidelines) document in the repository 
Consider implementing a team member [lifecyle](https://betterscientificsoftware.github.io/A-Team-Tools/) to facilitate the on- and off-boarding (temporary) team members 

# Documentation with Sphinx 
Sphinx is the most popular platform for creating documentation for Python projects.  Recommendations for Python code documentation: 
* Sphinx tutorial – [Getting started](https://sphinx-tutorial.readthedocs.io/start/) 
* Code Refinery – [Code documentation with Sphinx](https://coderefinery.github.io/documentation/) 
* Creating automatic [API references](http://hplgit.github.io/teamods/sphinx_api/html/) from Python docstrings 
* We recommend using the [Numpydoc](https://developer.lsst.io/python/numpydoc.html) style formatting of the docstring 
* General documentation [guidelines](https://documentation.divio.com/) for open source software 

# Python code development and maintenance 
 * Self-paced publicly available intermediate level training courses on tips and techniques for python code development and maintenance:  [Research software engineering with Python](https://alan-turing-institute.github.io/rse-course/html/index.html) and [Intermediate Research Software Development in Python](https://carpentries-incubator.github.io/python-intermediate-development/) 
* [Manage software dependencies](https://coderefinery.github.io/reproducible-research/03-dependencies/) by using a requirements.txt (pip) or environment.yml (conda) file in your project, this would ensure that your software is reproducible by others. 
Continuous Integration 
* Test design concepts and examples from [Code Refinery](https://coderefinery.github.io/testing/) 
* Follow a coding style/standard to ensure consistency in code development for a project that involves multiple developers. For Python, use the [PEP8 coding style guidelines](https://realpython.com/python-pep8/).  
* Code quality: Use [flake8](https://flake8.pycqa.org/en/latest/)  (static code analysis tool) to check the code against the PEP8 coding standard. Use [black](https://black.readthedocs.io/en/stable/) to format the code as per PEP8 coding standard. Use [pylint](https://pylint.org/) to detect code smells and to get suggestions for code refactoring.  
# FAIR and open-source software 
The references below provide guidelines to make your code FAIR (Findable, Accessible, Interoperable and Reusable) and ready for publishing.
* TU Delft – [Open Science](https://www.tudelft.nl/library/actuele-themas/openscience)
* Five [recommendations](https://fair-software.nl/) for FAIR (Findable, Accessible, Interoperable, Reusable) software
* Utrecht University – [Best practices in Writing Reproducible code](https://utrechtuniversity.github.io/workshop-computational-reproducibility/docs/index.html)
* TU Delft – [Guidelines on Research Software](https://zenodo.org/record/4629635#.Yek-vv7MJZc)
* TU Delft - [Open Science Community](https://osc-delft.github.io/)

# Relevant workshops and learning materials
* [Software Carpentry](https://swcarpentry.github.io/git-novice/) -  [Sign up](https://www.tudelft.nl/library/research-data-management/r/training-evenementen/training-voor-onderzoekers/software-carpentry-workshop) for the software carpentry workshop (free of cost) at TU Delft 
* [Code Refinery](https://coderefinery.github.io/git-intro/) - [Sign up](https://www.tudelft.nl/library/research-data-management/r/training-evenementen/training-voor-onderzoekers/coderefinery-workshop)