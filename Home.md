<p><font size="+4"><b>Behat Install / Usage</b></font><br />
<sub><a href="http://localhost:4567/Behat#details">[Table of Contents]</a></sub><br />
<sub><a href="Behat/ExampleFilesUCLA">[Example Files for UCLA]</a></sub></p>
<p><font size="+3"><b>Quick Start</b></font></p>
<blockquote>
<p><strong>Check requirements</strong></p>
<blockquote>
<pre><code>PHP 5.3+  
Composer  
Java  
Selenium  </code></pre>
</blockquote>
<p><strong>Install</strong> Create a new directory</p>
<blockquote>
<pre><code>$ mkdir ~/behat  
$ cd ~/behat  </code></pre>
</blockquote>
<p><strong>Generate the <a href="Behat/ExampleFilesUCLA#example-files-for-behat-at-ucla_composer-json">composer.json</a> file</strong></p>
<blockquote>
<pre><code>$ composer require behat/behat  &lt;br&gt;
$ composer require behat/mink  &lt;br&gt;
$ composer require behat/mink-extension  &lt;br&gt;
$ composer require behat/mink-goutte-driver  &lt;br&gt;
$ sudo apt-get install php5-curl  &lt;br&gt;
$ composer require behat/mink-selenium2-driver  &lt;br&gt;</code></pre>
</blockquote>
<p>This ceates <em>composer.json</em> and the <em>vendor</em> directory It may be necessary to add the following to the end of the <em>composer.json</em> file:</p>
<blockquote>
<pre><code>&quot;minimum-stability&quot;: &quot;dev&quot;,  
&quot;config&quot;: {  
    &quot;bin-dir&quot;: &quot;bin/&quot;  
}  </code></pre>
</blockquote>
<p>If the above code is added (or if the <em>composer.json</em> file was copied in), run <em>install</em></p>
<blockquote>
<pre><code>$ composer install  </code></pre>
</blockquote>
<p>Add to ~/.bashrc</p>
<blockquote>
<pre><code>$ export PATH=&quot;$HOME/behat/vendor/bin:$PATH&quot;  
$ source .bashrc  </code></pre>
</blockquote>
<p><strong>Verify Operation</strong></p>
<blockquote>
<pre><code>$ cd /home/darrowco/behat  
$ vendor/bin/behat --version  </code></pre>
</blockquote>
<p><strong>Configure for Testing</strong></p>
<ul>
<li>Copy in <a href="Behat/ExampleFilesUCLA#example-files-for-behat-at-ucla_behat-yml">behat.yml</a><br />
</li>
<li>run <em>init</em> to create a <em>/features</em> dir with some content</li>
</ul>
<blockquote>
<pre><code>$ cp ~/data/behat/behat.yml ~/behat  
$ ~/behat/vendor/bin/behat --init  </code></pre>
</blockquote>
<ul>
<li>Copy in the <a href="Behat/ExampleFilesUCLA#example-files-for-behat-at-ucla_featurecontext-php">FeatureContext.php</a><br />
</li>
<li>Copy in <a href="Behat/ExampleFilesUCLA#example-files-for-behat-at-ucla_test-feature">test.feature</a></li>
</ul>
<blockquote>
<pre><code>$ cp ~/data/behat/test.feature ~/behat/features/  
$ cp ~/data/behat/FeatureContext.php ~/behat/features/bootstrap  </code></pre>
</blockquote>
<p><strong>Start <a href="Selenium" class="uri">Selenium</a></strong></p>
<ul>
<li>interacts with browsers<br />
</li>
<li>allows Javascript events simulation</li>
</ul>
<blockquote>
<pre><code>java -jar ~/apps/linux/Selenium/selenium-server-standalone-2.53.0.jar  </code></pre>
</blockquote>
<p><strong>Test</strong></p>
<blockquote>
<pre><code>$ vendor/bin/behat --config behat.yml features/test.feature  </code></pre>
</blockquote>
<p>Response:</p>
<ul>
<li>The browser should open<br />
</li>
<li>The test should be visible in the browser<br />
</li>
<li>The <a href="Behat/ExampleFilesUCLA#example-files-for-behat-at-ucla_output">results should like like this</a>:</li>
</ul>
<blockquote>
<pre><code>darrowco@ubuntu:~/tests$ vendor/bin/behat --config behat.yml features/test.feature  
Feature: Book search
  In order to find books on library website
  As a Library user
  I need to be able to use Library services

  @javascript
  Scenario:                                  # features/test.feature:6
    Given I go to &quot;http://library.ucla.edu/&quot; # FeatureContext::visit()
    And I fill in &quot;Site Search&quot; with &quot;books&quot; # FeatureContext::fillField()
    And I press &quot;Search&quot;                     # FeatureContext::pressButton()
    Then I should see &quot;&quot;                     # FeatureContext::assertPageContainsText()

1 scenario (1 passed)
4 steps (4 passed)
0m8.18s (13.07Mb)
darrowco@ubuntu:~/tests$ </code></pre>
</blockquote>
</blockquote>
<hr />
<h2 id="details">Details</h2>
<p>[[<em>TOC</em>]]</p>
<h1 id="general">General</h1>
<h2 id="wikipedia-entry-for-behat"><a href="https://en.wikipedia.org/wiki/Behat_%28computer_science%29">Wikipedia entry for Behat</a></h2>
<ul>
<li>Test framework for behavior-driven development</li>
<li>written in the PHP programming language</li>
<li>Intended to aid communication between developers and stakeholders during software development process</li>
<li>It allows the clear documentation of testable examples of the software's intended behaviour</li>
<li>Test scenarios are written with Gherkin</li>
</ul>
<hr />
<h1 id="installing-ubuntu-14.04">Installing (Ubuntu 14.04)</h1>
<p><strong>Requirements</strong></p>
<ul>
<li><strong>PHP 5.3+</strong> <a href="Php">[install]</a></li>
<li><strong>Composer</strong> <a href="Composer">[install]</a></li>
<li><strong>Java</strong> <a href="Java">[install]</a></li>
<li><strong>Selenium</strong> <a href="Selenium">[install]</a></li>
</ul>
<p><strong>Download and Install</strong></p>
<blockquote>
<pre><code>$ php -r &quot;copy(&#39;https://getcomposer.org/installer&#39;, &#39;composer-setup.php&#39;);&quot;
$ php -r &quot;if (hash_file(&#39;SHA384&#39;, &#39;composer-setup.php&#39;) === &#39;92102166af5abdb03f49ce52a40591073a7b859a86e8ff13338cf7db58a19f7844fbc0bb79b2773bf30791e935dbd938&#39;) { echo &#39;Installer verified&#39;; } else { echo &#39;Installer corrupt&#39;; unlink(&#39;composer-setup.php&#39;); } echo PHP_EOL;&quot;
$ php composer-setup.php
$ php -r &quot;unlink(&#39;composer-setup.php&#39;);&quot;</code></pre>
</blockquote>
<p>This may become outdated; check for updates here: <a href="https://getcomposer.org/download/">Compser Download</a></p>
<h2 id="detailed-documentation">Detailed Documentation</h2>
<ul>
<li><a href="http://docs.behat.org/en/v2.5/quick_intro.html#installation">Quick Intro to Behat</a></li>
<li><a href="http://localhost:4567/Behat#installing-ubuntu-14-04_detailed-documentation">Behat</a></li>
<li><a href="https://docs.library.ucla.edu/display/~mansee8/How+to+install+behat+and+mink">Mansee Jadhav - How to install behat and mink</a></li>
<li>Mansee Jadhad - Slides - Testing with Behat and Mink <a href="http://localhost:4567/Behat/Testing%20with%20Behat%20And%20Mink.pdf">[pdf]</a> <a href="http://localhost:4567/Behat/Testing%20with%20Behat%20And%20Mink.pptx">[ppt]</a></li>
</ul>
<hr />
<h1 id="using">Using</h1>
<h2 id="basic-usage">Basic Usage</h2>
<h3 id="behat-and-associated-components">Behat and associated components</h3>
<p><strong>Behat</strong></p>
<ul>
<li>PHP framework and CLI application<br />
</li>
<li>wrapper around the whole process<br />
</li>
<li>features files loading</li>
<li>features files parsing</li>
<li>execution of actions in the browser</li>
<li>outputting the results on the CLI</li>
</ul>
<p><strong>Gherkin</strong></p>
<ul>
<li>Human-readable language used to define features that can be parsed and translated into PHP methods</li>
</ul>
<p><strong>Mink</strong></p>
<ul>
<li>Interacts with browsers, simulating a real user interaction<br />
</li>
<li>Communicates with Selenium using REST</li>
</ul>
<p><strong>Selenium</strong></p>
<ul>
<li>Web browser automation tool</li>
<li>Mink (and other applications) can communicate with it through a RESTful API to execute actions simulating user interaction</li>
</ul>
<h3 id="terms-of-behat">Terms of Behat</h3>
<p><sub>see <a href="http://localhost:4567/Behat/Behat%20integration%20-%20MoodleDocs.html">Behat Integration</a></sub></p>
<p><strong>Features</strong></p>
<ul>
<li>Human-readable list of scenarios that describes a feature</li>
</ul>
<p><strong>Scenarios</strong></p>
<ul>
<li>Human-readable list of steps to describe an expected behaviour</li>
</ul>
<p><strong>Steps</strong></p>
<ul>
<li>Human-readable sentences that describes an expected behavior or action<br />
</li>
<li>Steps are made of <em>Steps Definitions</em> describing 3 actions:
<ul>
<li>Given<br />
</li>
<li>When<br />
</li>
<li>Then</li>
</ul></li>
</ul>
<p><strong>Steps Definitions</strong></p>
<ul>
<li>PHP methods referenced by steps when matching it's regular expression<br />
</li>
<li>Regular expressions
<ul>
<li>Returned to the Php method as arguments</li>
<li>The arguments are associated with the DOM elements (and more?)</li>
</ul></li>
</ul>
<p><strong>Context</strong></p>
<ul>
<li>PHP class that groups steps definitions (as methods)<br />
</li>
<li>This definition is for <em>context</em> within the Behat scope</li>
</ul>
<p><strong>Selector Type / Locator</strong></p>
<ul>
<li>Selector Type: Use to select a node inside the page DOM<br />
</li>
<li>Locator: The string or value associated with the node specified</li>
</ul>
<blockquote>
<pre><code>Selector type = &quot;link&quot;, Locator = &quot;Link text&quot;  
Selector type = &quot;field&quot;, Locator = &quot;Field legend text&quot;  
Selector type = &quot;css&quot;, Locator = &quot;.css-class #id&quot;  
Selector type = &quot;xpath&quot;, Locator = &quot;//input[@id=&#39;id-value&#39;]&quot;  </code></pre>
</blockquote>
<blockquote>
<pre><code>$ behat --version</code></pre>
</blockquote>
<blockquote>
<pre><code>$ cd ~/behat
$ behat --init</code></pre>
</blockquote>
<blockquote>
<pre><code>|-- features
    `-- bootstrap
        `-- FeatureContext.php</code></pre>
</blockquote>
<h2 id="best-practices-and-workflow">Best Practices and Workflow</h2>
<p><strong>Behat feature files in a separate git repo</strong></p>
<p>We have a lot of PHP web applications and websites. I have created a behat/mink setup that will work for all of our apps/sites. I want all sites to share a common testing setup so I want to have the /test folder under each project as a Git submodule that contains the behat/mink setup as well as the features/bootstrap/FeatureContext.php that I have customized for our sites. BUT I want the .feature files to remain as part of the app Git repo.</p>
<p>You can place your feature files outside your submodule with the following configuration:</p>
<blockquote>
<pre><code>default:
    suites:
        default:
            paths:
                - %paths.base%/../features</code></pre>
</blockquote>
<p>Then your submodule containing the shared configuration could be in <strong>/test/behat</strong> while the feature files are placed in <strong>/test/features</strong> and are part of the main repository.</p>
<h2 id="examples">Examples</h2>
<ul>
<li><a href="Behat/Example_Files_UCLA">Example files that work for UCLA</a></li>
<li><a href="http://neverstopbuilding.com/interests/testing/">Testing</a></li>
</ul>
<h2 id="extending">Extending</h2>
<h2 id="detailed-documentation-1">Detailed Documentation</h2>
<ul>
<li><a href="https://docs.library.ucla.edu/display/~mansee8/Writing+Program+to+test+scenarios+via+Behat+and+Mink">Mansee Jadhav - Writing Program to test scenarios via Behat and Mink</a></li>
<li><a href="http://docs.behat.org/en/v2.5/quick_intro.html#basic-usage">Quick Intro to Behat</a></li>
</ul>
<hr />
<h1 id="local-content-and-links">Local Content and Links</h1>
<h2 id="local-html-files-images-downloads">Local HTML, files images, downloads</h2>
<ul>
<li><a href="http://localhost:4567/pages/Behat/">Local Dir Contents - HTML, Files, Images, downloads</a></li>
</ul>
<h2 id="remote-links-from-desktop-shortcuts">Remote Links from Desktop Shortcuts</h2>
<ul>
<li><p><a href="http://localhost:4567/links">Display List of Links from Desktop Shortcuts</a></p></li>
<li><p><a href="firefox%20-chrome%20chrome://browser/content/places/places.xul">Search Firefox Bookmarks</a></p></li>
<li><p><a href="chrome://browser/content/places/places.xul" class="uri">chrome://browser/content/places/places.xul</a></p></li>
<li><p><a href="edit/Behat">Edit</a> (move to footer)</p></li>
</ul>
