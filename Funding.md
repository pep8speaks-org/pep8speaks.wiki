# Case for funding

This page describes in detail why PEP 8 Speaks needs financial support and how donations can be made. Huge shoutout to [opensource.guide](https://opensource.guide/getting-paid/) and [nayafia/lemonade-stand](https://github.com/nayafia/lemonade-stand) for being the detailed resources I needed to write this. I will highly appreciate your suggestions and inputs on this document. You can reach me on email at himanshu@orkohunter.net or [message me on Twitter](https://twitter.com/OrkoHunter).

Table of Contents
=================

   * [Impact](#impact)
   * [Use of funds](#use-of-funds)
   * [Traction](#traction)
     * [Popular users](#popular-users)
   * [Value to funder](#value-to-funder)
   * [How to donate?](#how-to-donate)
      * [1. Open Collective](#1-open-collective)
      * [2. Liberapay](#2-liberapay)
      * [3. Paypal](#3-paypal)
   * [Sponsorship Tiers](#sponsorship-tiers)
      * [1. Backer](#1-backer)
      * [2. Silver Sponsor](#2-silver-sponsor)
      * [3. Gold Sponsor](#3-gold-sponsor)

# Impact

> Why is this project useful? Why do your users, or potential users, like it so much? 

Maintainers of Python projects have a difficult time reviewing Pull Requests by new contributors who may not be aware of the code style. Due to code style issues hidden in CI logs, they are often overlooked when accepting new contributions. This project makes reviewing Pull Requests a little bit easier by reviewing the Pull Request for code style issues.

Code Style is important. It improves readability, prevents potential bugs (code smells) and lowers the barrier for new contributors a little bit. The project is designed to be helpful to the maintainers of Python projects which receive code contributions.

PEP 8 Speaks was launched in early 2017. The project is constantly under development with additions and modifications of features. Users report back with suggestions and "feature requests" which helps in shaping the future of the project. Check out the list of open issues on GitHub to understand where this project is headed and the list of closed issues and Pull Requests to see how it has evolved.

# Use of funds

> What, exactly, will you accomplish with the proposed funding? Focus on project milestones or outcomes rather than paying a salary.

PEP 8 Speaks is a free and open source software. A fork of the software can be modified and hosted by anyone without the need of paying or contributing back to the project.

However, the GitHub app needs a host server to process the requests. [Heroku](https://www.heroku.com) (current provider) allows a certain number of free hosting hours. However, with the increasing number of users and webhook payloads to the server, this would not be possible. As of February 2019, PEP 8 Speaks needs a paid Heroku host ([dyno](https://www.heroku.com/dynos)) for the last two days of the month, due to the exhaustion of free hours.

Additional funds allow the use of developer tools (logging services, etc.) on the server to aid the debugging process, which is very time-consuming as of now. Future plans include supporting Gitlab and Bitbucket platforms as well, which would significantly include server load and make it extremely difficult to run on free heroku accounts.

Minimum funds required for hosting this project is $7 per month.

# Traction

> Try to collect evidence that your project matters, whether it’s metrics, anecdotes, or testimonials. Are there any companies or noteworthy people using your project right now? If not, has a prominent person endorsed it?

* [1200+ Projects](https://github.com/pep8speaks?direction=desc&sort=stars&tab=stars)
* [111 Organizations](https://github.com/OrkoHunter/pep8speaks/wiki/List-of-users-and-orgs#organizations)
* [175 Individual maintainers](https://github.com/OrkoHunter/pep8speaks/wiki/List-of-users-and-orgs#individual-maintainers)

### Popular users

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Link(s)</th>
  </tr>
  <tr>
    <td>Pandas</td>
    <td>Powerful data manipulation tools for Python</td>
    <td>
		<ul>
			<li><a href="https://github.com/pandas-dev/pandas">github.com/pandas-dev/pandas</a></li>
		</ul>
	</td>
  </tr>
  <tr>
    <td>Scikit Learn Contrib</td>
    <td>High quality scikit-learn compatible projects</td>
    <td>
		<ul>
			<li><a href="https://github.com/scikit-learn-contrib/imbalanced-learn">github.com/scikit-learn-contrib/imbalanced-learn</a></li>
			<li><a href="https://github.com/scikit-learn-contrib/hdbscan">github.com/scikit-learn-contrib/hdbscan</a></li>
		</ul>
	</td>
  </tr>
  <tr>
    <td>Spyder IDE</td>
    <td>The Scientific Python Development Environment</td>
    <td>
		<ul>
			<li><a href="https://github.com/spyder-ide/spyder">github.com/spyder-ide/spyder</a></li>
			<li><a href="https://www.spyder-ide.org">www.spyder-ide.org</a></li>
		</ul>
	</td>
  </tr>
  <tr>
    <td>Scikit Image</td>
    <td>Image Processing library in Python</td>
    <td>
		<ul>
			<li><a href="https://github.com/scikit-image/scikit-image">github.com/scikit-image/scikit-image</a></li>
		</ul>
	</td>
  </tr>
  <tr>
    <td>xarray (PyData)</td>
    <td>N-D labeled arrays and datasets in Python</td>
    <td>
		<ul>
			<li><a href="https://github.com/pydata/xarray">github.com/pydata/xarray</a></li>
			<li><a href="https://pydata.org">pydata.org</a></li>
		</ul>
	</td>
  </tr>
  <tr>
    <td>Astronomy organizations in Python</td>
    <td>
		<ul>
			<li>Astroquery (AstroPy)</li>
			<li>Space Telescope Science Institute - Operated by AURA for NASA</li>
		    <li>SunPy - Python for Solar Physics</li>
		    <li>StingraySoftware - X-Ray Spectral Timing Made Easy</li>
			<li>Gravitational-wave Astronomy - Python Software for Gravitational-wave Astronomy</li>
		</ul>
	</td>
    <td>
		<ul>
			<li><a href="https://github.com/astropy/astroquery">github.com/astropy/astroquery</a></li>
			<li><a href="https://github.com/spacetelescope">github.com/spacetelescope</a></li>
			<li><a href="https://github.com/sunpy">github.com/sunpy</a></li>
			<li><a href="https://github.com/StingraySoftware">github.com/StingraySoftware</a></li>
			<li><a href="https://github.com/gwastro">github.com/gwastro</a></li>
		</ul>
	</td>
  </tr>
  <tr>
    <td>Sebastian Raschka</td>
    <td>Author of "Python Machine Learning." Machine Learning researcher &amp; open source contributor. Asst. Prof. of Statistics @ UW-Madison.</td>
    <td>
		<ul>
			<li><a href="https://github.com/rasbt">github.com/rasbt</a></li>
			<li><a href="https://twitter.com/rasbt/status/833371681456582657">https://twitter.com/rasbt/status/833371681456582657</a></li>
			<li><a href="https://twitter.com/rasbt/status/1107163095036841984">https://twitter.com/rasbt/status/1107163095036841984</a></li>
		</ul>
	</td>
  </tr>
  <tr>
    <td>Mycroft AI</td>
    <td>An Open Source Artificial Intelligence for Everyone</td>
    <td>
		<ul>
			<li><a href="https://github.com/MycroftAI/mycroft-core">github.com/MycroftAI/mycroft-core</a></li>
			<li><a href="https://mycroft.ai">mycroft.ai</a></li>
		</ul>
	</td>
  </tr>
</table>

[See the complete list of organizations and users.](https://github.com/OrkoHunter/pep8speaks/wiki/List-of-users-and-orgs)

# Value to funder

> Funders, whether your employer or a grantmaking foundation, are frequently approached with opportunities. Why should they support your project over any other opportunity? How do they personally benefit?

You will receive attention from a lot of Open Source Python developers and scientists.

Here are some relevant statistics -

- PEP 8 Speaks bot has commented over ~8000 Public Pull Requests - [Source](https://github.com/search?o=desc&q=commenter%3Apep8speaks&s=comments&type=Issues)
- Thousands of people (guesstimate) interact with the @pep8speaks bot.
- The GitHub repository is visited by ~300 unique visitors every month (Source: GitHub Traffic data)


# How to donate?

> Does the funder have any requirements around disbursal? For example, you may need to be a nonprofit or have a nonprofit fiscal sponsor. Or perhaps the funds must be given to an individual contractor rather than an organization. These requirements vary between funders, so be sure to do your research beforehand.

*If you are an organization or for profit corporation and you you need a donation receipt to do taxes, please use the Open Collective option. If you are an individual Liberapay/Paypal is the easiest option.*

## 1. Open Collective

[![https://opencollective.com/pep8speaks/](https://opencollective.com/pep8speaks/tiers/backer.svg?avatarHeight=36)](https://opencollective.com/pep8speaks)

Open Collective is a US based non profit (501c6) host and makes it easy for companies to support the project. Funds donated via OpenCollective are managed with transparent expenses and will be used for the expenses for the hosting services. Read more about [Open Collective](https://opencollective.com/opensourcecollective).

## 2. Liberapay

[![Donate](https://img.shields.io/liberapay/receives/OrkoHunter.svg?logo=liberapay)](https://liberapay.com/OrkoHunter)

## 3. Paypal

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.me/orkohunter)

Please email after the payment at himanshu@orkohunter.net with your or your company’s details to be put up on Project pages and websites.

# Sponsorship Tiers

## 1. Backer

All dollars matter. Contribute $2 or more and get your Name and Link to your site in the [Project README](https://github.com/orkohunter/pep8speaks) and the [project website](https://pep8speaks.com).

## 2. Silver Sponsor

$3 per month. You will get your Logo, Name, and Link to your site in the [Project README](https://github.com/orkohunter/pep8speaks) and the [project website](https://pep8speaks.com).

## 3. Gold Sponsor

$84 per year. This will cover all the hosting costs for one year. You will get your Logo, Name, and Link to your site in the [Project README](https://github.com/orkohunter/pep8speaks) and the [project website](https://pep8speaks.com). Your info will be added in [@pep8speaks](https://github.com/pep8speaks)'s GitHub bio.

---

Personal note: This is my first time asking for financial support for an Open Source project and I am very interested in doing this experiment. I highly appreciate and await all your suggestions/comments/feedback. You can reach me on email at himanshu@orkohunter.net or [message me on Twitter](https://twitter.com/OrkoHunter).