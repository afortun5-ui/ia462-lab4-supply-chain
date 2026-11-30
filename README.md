What this Repository is:

This repository is supposed to represent fundamental supply chain configuration practices such as enabling basic security features on GitHub, managing ruleset to ensure pipeline integrity, showcasing how vulnerable packages can be identified with dependabots an other security features which was observed with our python Flask application.



Every supply-chain control you enabled, mapped back to Week 8 slide titles:
- Pinning vs. Floating Dependencies:
We utilized fixed, specific versions for our applications rather than using a floating range. This is due to preventing other insecure versions from being grabbed and used. All software versions have their own unique vulnerabilities and understanding that narrowing that gap to only permit a set specific version would dramatically increase dependency resiliance. (Chapter 8 Slides, slide 9)
Expressed when we had created our Flask application to use a set version for python and werkzug (versions 3.0.3 for each and eventually 2.0.0).

- GitHub Dependency Security Tools:
We used Dependancy Graphs to create a logical map of all dependancies interacting with our supply chain. (Week 8 Slides, slide 8)
Dependabot Alerts were enabled to allow us to be notified when any notable vulnerabilities are detected and require remediation. (Week 8 Slides, slide 8)
Dependabot Security Updates are present as well for Dependabot to behave autonomously to assess and update vulnerable dependancies. (Week 8 Slides, slide 8)

- Dependency Confusion & Supply Chain Attacks
Dependency confusion spawns from exploiting the resolution manager for package installers. This would allow an attacker to confuse the installation client to install not from official sources, but from a malicious source. This can enable a sleuth of supply chain attacks over vulnerable package installation. This is remediated with the presence of using fixed dependency versions, utilizing Push Protection features to prevent the main branch from being altered, inclusion of password obfuscation to prevent user credentials from being harvested and leveraged for future use by an attacker (Week 8 Slides, slides 7 - 10)

- Securing Dependencies in GitHub Actions
All dependencies utilized within this repository are subjected to used knonw-good SHA256 hashes to ensure the integrity of each dependency used. These hashes are mandatory to ensure the correct, official dependancy is grabbed and used as hashes behave as a mechanism to uniquely identify one package from another to prevent a malicious actor from instering a malicious dependency. (Week 8 Slides, slide 11)

- Software Bill of Materials (SBOM)
A formal, machine-readable inventory regarding all the components, dependencies and dependency version associated with packages and other software artifacts. This behaves as a digest for every present aspect within software and is extremely sought after to prevent supply-chain abuse to detect software which may have packaged malware or vulnerabilities. SBOM is constructed off the syft tool used for package auditing procedures (Week 8 Slides, slide 13)

- Integrating Dependency Scanning into CI/CD
Dependency scanning includes automated security checks such as auditing all pushed commits with the assistance of pip-audit to detect severe vulnerabilities.  (Week 8 Slides, slide 14)
Pip-licenses are also mandated due to their ability to prevent non-complianct and incompatable licesenses to waive legal and compliance consequences.  (Week 8 Slides, slide 14)
SBOM logs being pushed to all artifacts upon the repository are built from aid from syft to ensure a paper trail is retained at all times with the contents of software for each version utilized.  (Week 8 Slides, slide 14)
Trivy assisted in generating CVE reports that can be referenced back to our pipeline; in the event a CVE is discovered, it's severity would allow security researchers and architects to patch these vulnerabilities of the images used.  (Week 8 Slides, slide 14)

- GitHub's Dependency Review Action
Dependency review on PR built off GitHub's Dependancy Review Action is paramount to restrict vulnerable dependancies within PRs to prevent the main branch from reciving these vulnerabilities due to merging. (Week 8 Slides, slide 14)
GitHub Dependency Review Action will constantly consult new vulnerable packages, version downgrades, and license violations. (Week 8 Slides, slide 15)

A short "How to reproduce the vulnerable-PR demo" section

1. Click Current Branch dropdown → New Branch
2. Configure a custom branch name
3. Click Create Branch
4. Modify the requirements.txt file and downgrade flask and wergzeug from 3.0.3 to 2.0.0
5. Regenerate the lock for requirements.lock
6. Commit your changes to the branch
7. Allow the changes to be scanned by our pipeline and branch rules.
8. Observe that merging the vulnerable PR was prevented
9. Close the pull request
10. Migrate back to the main branch
11. Allow changes to be syncronized with the main branch
