The Continuous Integration/Continuous deployment pipeline works like this:
1. You create a **pull request** to the Organization's master branch
2. The PR triggers a **Travis CI build**, making sure no errors are in your code, and that it's fully linted
3. Code is now mergeable, and **another teammate can merge the code** after a review
4. When code is pushed/merged to Organization's master branch, a **new Docker image is created** on Docker Hub
3. After the image has been built...