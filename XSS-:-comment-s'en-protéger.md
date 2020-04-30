

  <p class="c32 title" id="h.5im8nzfetqxe"><span class="c16">How to avoid XSS in e.contr&ocirc;le - guidelines</span>
  </p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">April 2020 </span></p>
  <p class="c2"><span class="c0">Written by Estelle Comment, to the best of her knowledge, which is not perfect at
      all.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">If you are confident you know how XSS attacks work, you may like to go straight to
      &ldquo;Guidelines for avoiding XSS&rdquo;.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c36"><span class="c10 c7"><a class="c9" href="#h.rw5ph5tzz92x">What is XSS ?</a></span></p>
  <p class="c22"><span class="c10 c7"><a class="c9" href="#h.jgl1t07bk8qf">Example in e.contr&ocirc;le :</a></span></p>
  <p class="c22"><span class="c10 c7"><a class="c9" href="#h.ycjzky73quor">What damage can be done with XSS?</a></span>
  </p>
  <p class="c22"><span class="c10 c7"><a class="c9" href="#h.t739afuxeruo">How can we test that we are not subject to
        XSS attacks?</a></span></p>
  <p class="c22"><span class="c10 c7"><a class="c9" href="#h.u7vw435rrjxd">What can we do to guard against XSS
        attacks?</a></span></p>
  <p class="c22"><span class="c10 c7"><a class="c9" href="#h.hiikyv2q5vu2">Escaping : what does it mean?</a></span></p>
  <p class="c22"><span class="c10 c7"><a class="c9" href="#h.p6bxppi5t5ao">Use templates and frameworks : they do the
        escaping for you!</a></span></p>
  <p class="c18"><span class="c10 c7"><a class="c9" href="#h.61r7w1qk1i0s">Guidelines for avoiding XSS</a></span></p>
  <p class="c22"><span class="c10 c7"><a class="c9" href="#h.ikrt30qrgdw3">Know what data is risky is what data is
        safe</a></span></p>
  <p class="c22"><span class="c10 c7"><a class="c9" href="#h.yfrih31gdiqa">Use frontend frameworks which help with
        escaping (Vue, Django templates, React, &hellip;)</a></span></p>
  <p class="c40"><span class="c10 c7"><a class="c9" href="#h.iqj7mk8myyov">But know your framework&rsquo;s
        limits!</a></span></p>
  <p class="c40"><span class="c10 c7"><a class="c9" href="#h.tu31tqw08bsi">Note for Vue : if template is not wholly
        built by Vue, it&rsquo;s risky</a></span></p>
  <p class="c40"><span class="c10 c7"><a class="c9" href="#h.b89880a8z05k">Note for Django templates : only
        HTML-escaping</a></span></p>
  <p class="c40"><span class="c10 c7"><a class="c9" href="#h.ev0dr8582gqm">Your dependencies can bring
        vulnerabilities</a></span></p>
  <p class="c22"><span class="c10 c7"><a class="c9" href="#h.hvuwt0veukk4">Only inject unsafe data in safe places in the
        docs</a></span></p>
  <p class="c40"><span class="c10 c7"><a class="c9" href="#h.q6sspy5xoevh">Unsafe places</a></span></p>
  <p class="c40"><span class="c10 c7"><a class="c9" href="#h.rc7ti5mq7oyv">Safe-ish places</a></span></p>
  <p class="c23"><span class="c10 c7"><a class="c9" href="#h.x9uib4pbbbf6">In HTML Element Content:</a></span></p>
  <p class="c23"><span class="c10 c7"><a class="c9" href="#h.8q6nkmj47wz1">In HTML Common Attributes, only safe ones
        :</a></span></p>
  <p class="c23"><span class="c10 c7"><a class="c9" href="#h.estbho93cx1n">In certain places in javascript, with
        javascript-specific escaping</a></span></p>
  <p class="c23"><span class="c10 c7"><a class="c9" href="#h.gy23p28wu6mv">In certain places in CSS, with CSS-specific
        encoding</a></span></p>
  <p class="c28"><span class="c10 c7"><a class="c9" href="#h.hvmiojcssnwz">In URL query params</a></span></p>
  <p class="c17 c46"><span class="c0"></span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <h2 class="c34" id="h.rw5ph5tzz92x"><span class="c38 c31 c27">What is XSS ? </span></h2>
  <p class="c2"><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://owasp.org/www-community/attacks/xss/&amp;sa=D&amp;ust=1588245407757000">https://owasp.org/www-community/attacks/xss/</a></span>
  </p>
  <h3 class="c19" id="h.jgl1t07bk8qf"><span class="c20">Example in e.contr&ocirc;le : </span></h3>
  <p class="c2"><span class="c0">An evil auditor creates a questionnaire whose title is : </span></p>
  <p class="c2"><span class="c0">&ldquo;Evil questionnaire &lt;script&gt;evilJsScript()&lt;/script&gt;&rdquo;</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">An unsuspecting audited user opens the page to view the questionnaire. The page
      template contains : </span></p>
  <p class="c2"><span class="c0">&lt;div&gt;</span></p>
  <p class="c2"><span class="c0">&nbsp; { questionnaire.title }</span></p>
  <p class="c2"><span class="c0">&lt;/div&gt;</span></p>
  <p class="c2"><span class="c0">What happens? </span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c14 c27 c15">If we don&rsquo;t guard properly against XSS : </span></p>
  <p class="c2"><span>The client</span><span class="c0">&nbsp;browser fills in the template, and renders this HTML :
    </span></p>
  <p class="c2"><span class="c0">&lt;div&gt;</span></p>
  <p class="c2"><span class="c0">&nbsp; Evil questionnaire &lt;script&gt;evilJsScript()&lt;/script&gt;</span></p>
  <p class="c2"><span class="c0">&lt;/div&gt;</span></p>
  <p class="c2"><span class="c0">Which means we see the words &ldquo;Evil questionnaire&rdquo;, and the browser executes
      evilJsScript. (the string &ldquo;&lt;script&gt;evilJsScript()&lt;/script&gt;&rdquo; is not displayed on the screen
      : the browser thinks it&rsquo;s a separate HTML tag, and treats it as such)</span></p>
  <p class="c2"><span>This is a </span><span class="c15">script</span><span>&nbsp;</span><span
      class="c14 c27 c15">injection.</span></p>
  <p class="c2 c17"><span class="c14 c27 c15"></span></p>
  <p class="c2"><span class="c0">The injection doesn&rsquo;t have to be JS : you can inject flash, or HTML + CSS (for
      instance, the HTML can insert an &ldquo;evil button&rdquo; which redirects the user to a fake website, or the CSS
      could hide existing buttons to replace them with fake ones). XSS is a wide field of attacks.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <h3 class="c19" id="h.ycjzky73quor"><span class="c20">What damage can be done with XSS?</span></h3>
  <p class="c2"><span class="c0">It depends what&rsquo;s in the script!</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://owasp.org/www-community/attacks/xss/&amp;sa=D&amp;ust=1588245407760000">From
        OWASP</a></span><span class="c0">&nbsp;:</span></p>
  <p class="c2"><span class="c0">&ldquo;They commonly include transmitting private data, like cookies or other session
      information, to the attacker, redirecting the victim to web content controlled by the attacker, or performing
      other malicious operations on the user&rsquo;s machine under the guise of the vulnerable site.&rdquo;</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">For e.contr&ocirc;le, attacks could for example : </span></p>
  <ul class="c30 lst-kix_ytdf3zotyb7f-0 start">
    <li class="c2 c4"><span class="c0">Change the link in the button that goes to the questionnaire page, to go to a
        fake questionnaire page on another website &ldquo;e-controle-beta.cccomptes.fr&rdquo; (the URL is wrong but
        close enough that the user doesn&rsquo;t notice). Then the audited user gives sensitive audit documents to the
        evil website.</span></li>
    <li class="c2 c4"><span class="c0">If the user is an auditor, the attacking script can reuse the session cookies to
        send an API request to create a control (used to trick someone), or modify an existing questionnaire. </span>
    </li>
    <li class="c2 c4"><span class="c0">The attacking script sends the user&rsquo;s session cookies to an evil website.
        That way, the evil website&rsquo;s owner can connect to e.contr&ocirc;le as the user, and perform any actions
        the user could do. For example, they add users to a control, to spy on it.</span></li>
  </ul>
  <h3 class="c19" id="h.t739afuxeruo"><span class="c20">How can we test that we are not subject to XSS attacks? </span>
  </h3>
  <p class="c2"><span class="c0">We can test for the most obvious ones, like the one explained above. </span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">For all forms on your website, write in the text field
      &ldquo;&lt;script&gt;alert(&lsquo;We are vulnerable to xss!&rsquo;)&lt;/script&gt;&rdquo; and submit. </span></p>
  <p class="c2"><span class="c0">Then navigate around the pages. If you see a popup saying &ldquo;We are vulnerable to
      xss!&rdquo;, well, you are. :)</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">Note that this is only a basic JS script injection attack, and there are many other
      types (attackers are so creative!), so that test is not enough to guarantee security.</span></p>
  <p class="c2"><span>You can try to break your site with various inputs from </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://owasp.org/www-community/xss-filter-evasion-cheatsheet&amp;sa=D&amp;ust=1588245407762000">this
        fun list from OWASP</a></span><span>.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <h3 class="c19" id="h.u7vw435rrjxd"><span class="c20">What can we do to guard against XSS attacks?</span></h3>
  <ol class="c30 lst-kix_ysemv7wpgit1-0 start" start="1">
    <li class="c2 c4"><span class="c0">Guard your inputs : </span></li>
  </ol>
  <p class="c2"><span class="c0">Do not accept dangerous inputs : for the example above, the server can refuse to save
      the string &ldquo;&lt;script&gt;&rdquo;, or refuse the character &ldquo;&lt;&rdquo;, &hellip; It can also escape
      the content to make it safe. (see below about escaping) Etc.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <ol class="c30 lst-kix_ysemv7wpgit1-0" start="2">
    <li class="c2 c4"><span class="c0">Limit the scope of the attack if it happens :</span></li>
  </ol>
  <p class="c2"><span class="c0">Protect the user&rsquo;s cookies with appropriate headers to stop them from being used
      for queries to other websites. Use CSP (content security policy). Etc.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <ol class="c30 lst-kix_ysemv7wpgit1-0" start="3">
    <li class="c2 c4"><span class="c0">Guard your outputs : </span></li>
  </ol>
  <p class="c2"><span class="c0">Escape user-provided content in your templates (see below about escaping)</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <h3 class="c19" id="h.hiikyv2q5vu2"><span class="c20">Escaping : what does it mean?</span></h3>
  <p class="c2"><span class="c0">In the example above, the template that is vulnerable to attack is this : </span></p>
  <p class="c2"><span class="c0">&lt;div&gt;</span></p>
  <p class="c2"><span class="c0">&nbsp; { questionnaire.title }</span></p>
  <p class="c2"><span class="c0">&lt;/div&gt;</span></p>
  <p class="c2"><span class="c0">(this could be any type of template : Django template for python, JSP template for
      Java, Vue template for JS, &hellip; This is a generic example)</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">If instead we do : </span></p>
  <p class="c2"><span class="c0">&lt;div&gt;</span></p>
  <p class="c2"><span class="c0">&nbsp; { questionnaire.title.replace(&lsquo;&lt;&rsquo;, &lsquo;&amp;gt;&rsquo;)
      }</span></p>
  <p class="c2"><span class="c0">&lt;/div&gt;</span></p>
  <p class="c2"><span class="c0">What happens? </span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">The browser will render this html : </span></p>
  <p class="c2"><span class="c0">&lt;div&gt;</span></p>
  <p class="c2"><span class="c0">&nbsp; Evil questionnaire &amp;gt;script&gt; evilJsScript() &amp;gt;/script&gt;</span>
  </p>
  <p class="c2"><span class="c0">&lt;/div&gt;</span></p>
  <p class="c2"><span class="c0">There is no valid &lt;script&gt; tag in this HTML, so no script is executed. </span>
  </p>
  <p class="c2"><span class="c0">On the page, we see : </span></p>
  <p class="c2"><span class="c0">&nbsp; Evil questionnaire &lt;script&gt; evilJsScript() &lt;/script&gt;</span></p>
  <p class="c2"><span class="c0">(because &ldquo;&amp;gt;&rdquo; is the HTML entity for &ldquo;&lt;&rdquo;)</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">Attack failed! :tadaa:</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span>This is called </span><span class="c15">HTML escaping</span><span class="c0">. In practice, we
      escape all characters that could cause trouble: &nbsp;&ldquo;&lt;&rdquo;, &ldquo;&gt;&rdquo;,
      &ldquo;&lsquo;&rdquo;, &ldquo;&rdquo;&rdquo;, &ldquo;/&rdquo;, etc</span></p>
  <p class="c2"><span>Play with it : see how HTML is transformed by escaping in </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=http://www.htmlescape.net/htmlescape_tool.html&amp;sa=D&amp;ust=1588245407766000">this
        tool</a></span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span>It also means that if a non-evil user </span><span>wanted</span><span class="c0">&nbsp;to call
      their questionnaire &ldquo;Questions if number of employees &lt; 5&rdquo;, then it will be displayed nicely to
      them. (After all, most users are not evil, we want our website to be usable!)</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <h3 class="c19" id="h.p6bxppi5t5ao"><span class="c20">Use templates and frameworks : they do the escaping for
      you!</span></h3>
  <p class="c2"><span class="c0">Escaping properly is tricky to do, do NOT do it by hand. Use a framework that will do
      it for you.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">Ex : Django templates does HTML escaping for you. If you template says : </span></p>
  <p class="c2"><span class="c0">&lt;div&gt;</span></p>
  <p class="c2"><span class="c0">&nbsp; {{ questionnaire.title }}</span></p>
  <p class="c2"><span class="c0">&lt;/div&gt;</span></p>
  <p class="c2"><span class="c0">Then anything inside the {{}} is HTML-escaped, by default.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span>Avoid deactivating this escaping (with the |safe filter or the mark_safe function) unless you
      really understand the consequences : read and understand </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html&amp;sa=D&amp;ust=1588245407768000">this
        OWASP cheatsheet on avoiding XSS</a></span><span class="c0">.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <h2 class="c34" id="h.61r7w1qk1i0s"><span class="c31 c27 c38">Guidelines for avoiding XSS</span></h2>
  <p class="c2"><span class="c0">These guidelines were written by Estelle, to the best of her knowledge. They are not
      perfect. But it&rsquo;s a good start.</span></p>
  <ul class="c30 lst-kix_azv7aw98j6ym-0 start">
    <li class="c4 c19">
      <h3 id="h.ikrt30qrgdw3" style="display:inline"><span class="c20">Know what data is risky is what data is
          safe</span></h3>
    </li>
  </ul>
  <p class="c2"><span class="c0">Any data that was provided by users is potentially unsafe.</span></p>
  <p class="c2"><span>Ex : In e.contr&ocirc;le, questionnaires are filled in by users. So </span><span
      class="c12">questionnaire.title</span><span>, </span><span
      class="c12">questionnaire.themes[0].description</span><span class="c0">, etc, are potentially attack
      vectors.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span>So if I see in a template : </span><span class="c12">{{ questionnaire.description }}</span><span
      class="c0">, I should know that it&rsquo;s risky, and try not to do anything stupid.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span>Conversely, </span><span class="c12">{{ questionnaire.id }}</span><span class="c0">&nbsp;is safe :
      it&rsquo;s just a number, and the server assigned it, not the user.</span></p>
  <p class="c2"><span class="c12">{{ settings.SUPPORT_EMAIL_ADDRESS }}</span><span class="c0">&nbsp;is also safe :
      it&rsquo;s a setting in the server configuration. It hasn&rsquo;t been set by a user. (If a malicious user has
      access to settings in the server filesystem, then they will not be doing XSS, they already have access to your
      data.)</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span>Every time you use data in your frontend, keep in mind whether it&rsquo;s user-provided or not. If
      it is, it should be escaped properly.</span></p>
  <ul class="c30 lst-kix_rylp24u0ti2f-0 start">
    <li class="c19 c4">
      <h3 id="h.yfrih31gdiqa" style="display:inline"><span class="c20">Use frontend frameworks which help with escaping
          (Vue, Django templates, React, &hellip;)</span></h3>
    </li>
  </ul>
  <p class="c2"><span class="c0">Avoid building the DOM directly &ldquo;by hand&rdquo; in your javascript : </span></p>
  <p class="c2"><span class="c12 c26 c47">var</span><span class="c5">&nbsp;d = </span><span
      class="c12 c35 c26">document</span><span class="c5">.createElement(</span><span
      class="c12 c25">&#39;div&#39;</span><span class="c5 c31">);</span></p>
  <p class="c2"><span class="c5 c31">d.innerHTML = userProvidedData; &nbsp;// DON&rsquo;T DO THIS WITHOUT
      ESCAPING</span></p>
  <p class="c42"><span class="c12 c26 c35">document</span><span class="c5">.body.appendChild(d);</span></p>
  <p class="c2"><span>If you really have to do it, here is an </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html&amp;sa=D&amp;ust=1588245407773000">OWASP
        cheatsheet on avoiding DOM-based XSS</a></span><span class="c0">&nbsp;to do it safely (spoiler : it&rsquo;s hard
      to get it right).</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <h4 class="c33" id="h.iqj7mk8myyov"><span class="c39 c31 c27">But know your framework&rsquo;s limits!</span></h4>
  <p class="c2"><span>Whatever frontend framework you use, </span><span class="c15">know which functions disable
      escaping</span><span class="c0">:</span></p>
  <ul class="c30 lst-kix_v4ph8c4a0408-0 start">
    <li class="c2 c4"><span>Vue.js : </span><span class="c7"><a class="c9"
          href="https://www.google.com/url?q=https://vuejs.org/v2/api/%23v-html&amp;sa=D&amp;ust=1588245407774000">v-html</a></span>
    </li>
    <li class="c2 c4"><span>Django : </span><span class="c7"><a class="c9"
          href="https://www.google.com/url?q=https://docs.djangoproject.com/en/2.2/ref/templates/builtins/%23std:templatefilter-safe&amp;sa=D&amp;ust=1588245407774000">safe</a></span><span>&nbsp;filter
        and </span><span class="c7"><a class="c9"
          href="https://www.google.com/url?q=https://docs.djangoproject.com/en/2.2/ref/templates/builtins/%23autoescape&amp;sa=D&amp;ust=1588245407774000">autoescape
          tag</a></span><span>&nbsp;in templates, </span><span class="c7"><a class="c9"
          href="https://www.google.com/url?q=https://docs.djangoproject.com/en/3.0/ref/utils/%23django.utils.safestring.mark_safe&amp;sa=D&amp;ust=1588245407775000">mark_safe</a></span><span
        class="c0">&nbsp;function in code</span></li>
  </ul>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c15">Do not use these functions</span><span>&nbsp;unless you have to and you know what you
      are doing (read and understand </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html&amp;sa=D&amp;ust=1588245407775000">this
        OWASP cheatsheet on avoiding XSS</a></span><span class="c0">.)</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">Generally, read what doc your framework has about what protection against XSS it
      offers, so that you know if there&rsquo;s things you should watch out for. </span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <h4 class="c33" id="h.tu31tqw08bsi"><span class="c39 c31 c27">Note for Vue : if template is not wholly built by Vue,
      it&rsquo;s risky</span></h4>
  <p class="c2"><span>Described as the first risk in </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://vuejs.org/v2/guide/security.html%23Rule-No-1-Never-Use-Non-trusted-Templates&amp;sa=D&amp;ust=1588245407776000">Vue
        docs</a></span><span class="c0">. </span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">Don&rsquo;t add user-provided input &ldquo;by hand&rdquo; in your templates, without
      using Vue&rsquo;s syntax.</span></p>
  <p class="c2"><span class="c0">This is not ok (because there&rsquo;s no escaping) : </span></p>
  <p class="c2"><span class="c26 c41">new</span><span class="c13 c31">&nbsp;Vue({</span></p>
  <p class="c2"><span class="c13">&nbsp; </span><span class="c29 c26">el</span><span class="c13">: </span><span
      class="c26 c37">&#39;#app&#39;</span><span class="c13 c31">,</span></p>
  <p class="c2"><span class="c13">&nbsp; </span><span class="c26 c29">template</span><span class="c13">: </span><span
      class="c37 c26">`&lt;div&gt;`</span><span class="c13">&nbsp;+ userProvidedString + </span><span
      class="c37 c26">`&lt;/div&gt;`</span><span class="c13">&nbsp;</span><span class="c26 c48">// NEVER DO THIS</span>
  </p>
  <p class="c2"><span class="c13">})</span></p>
  <p class="c2"><span>This is o</span><span class="c0">k : </span></p>
  <p class="c2"><span class="c41 c26 c44">new</span><span class="c13 c31">&nbsp;Vue({</span></p>
  <p class="c2"><span class="c13">&nbsp; el: </span><span class="c37 c26 c44">&#39;#app&#39;</span><span
      class="c13 c31">,</span></p>
  <p class="c2"><span class="c13">&nbsp; template: </span><span
      class="c37 c26 c44">`&lt;div&gt;{{ userProvidedString }}&lt;/div&gt;`</span><span class="c13">&nbsp;</span><span
      class="c48 c26 c44">// USE VUE SYNTAX</span></p>
  <p class="c2"><span class="c13 c31">})</span></p>
  <p class="c2 c17"><span class="c13 c31"></span></p>
  <p class="c2"><span>A tricky version of t</span><span>his can happen when </span><span class="c15">mixing server-side
      templating (like Django templates or PHP) with Vue</span><span class="c0">.</span></p>
  <p class="c2"><span class="c0">Even if the server template escapes HTML, it will not escape vue-specific syntax, which
      can be used to attack Vue code. </span></p>
  <p class="c2"><span>Example of XSS (inspired from </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://github.com/dotboris/vuejs-serverside-template-xss&amp;sa=D&amp;ust=1588245407780000">this
        online example</a></span><span class="c0">) : One of your server-rendered templates has a piece of Vue in it. It
      looks like this : </span></p>
  <p class="c2"><span class="c14 c12">... some html ...</span></p>
  <p class="c2"><span class="c14 c12">&lt;div id=&rdquo;my-vue-app&rdquo;&gt; &lt;!-- this element is the template for
      Vue &rarr;</span></p>
  <p class="c2"><span class="c14 c12">&nbsp; ... some html ...</span></p>
  <p class="c2"><span class="c14 c12">&nbsp; {{ variableFilledInByServerTemplate }}</span></p>
  <p class="c2"><span class="c14 c12">&nbsp; ... more html ...<br>&lt;/div&gt;</span></p>
  <p class="c2"><span class="c14 c12">... more html ...</span></p>
  <p class="c2"><span class="c0">In example above, the user has previously input the string : </span></p>
  <p class="c2"><span class="c12">variableFilledInByServerTemplate = &ldquo;{{ evilFunction() }}&rdquo;</span><span
      class="c0">. &nbsp;</span></p>
  <p class="c2"><span class="c0">None of the characters are dangerous for HTML (like &lt; or &ldquo;), so the
      server&rsquo;s HTML-escaping leaves it as-is, and produces this template which is run by Vue: </span></p>
  <p class="c2"><span class="c12 c14">... some html ...</span></p>
  <p class="c2"><span class="c14 c12">&lt;div id=&rdquo;my-vue-app&rdquo;&gt; &lt;!-- this element is the template for
      Vue &rarr;</span></p>
  <p class="c2"><span class="c14 c12">&nbsp; ... some html ...</span></p>
  <p class="c2"><span class="c14 c12">&nbsp; {{ evilFunction }}</span></p>
  <p class="c2"><span class="c14 c12">&nbsp; ... more html ...<br>&lt;/div&gt;</span></p>
  <p class="c2"><span class="c14 c12">... more html ...</span></p>
  <p class="c2"><span class="c0">You have an XSS attack! Vue will execute evilFunction.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span>Generally attacks happen more easily in places where different languages interact (JS code in
      HTML, JS in CSS, ...) so </span><span class="c15">avoid mixing frontend frameworks</span><span class="c0">.</span>
  </p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span>In e.contr&ocirc;le, this is a concern. When loading a page, a big piece of server data, in JSON
      format, is passed to the Vue component that runs the page. This means we have a mix of Django templates and Vue.
      It&rsquo;s a common situation (</span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html%23rule-31---html-escape-json-values-in-an-html-context-and-read-the-data-with-jsonparse&amp;sa=D&amp;ust=1588245407785000">Rule
        3.1 in OWASP cheatsheet</a></span><span class="c0">). </span></p>
  <p class="c2"><span>We</span><span>&nbsp;applied </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html%23html-entity-encoding&amp;sa=D&amp;ust=1588245407786000">this
        method from OWASP</a></span><span>&nbsp;to make sure XSS is blocked.</span></p>
  <p class="c2"><span class="c0">(TODO : link to e-controle release where fixed, probably 1.17) </span></p><sup><a
      href="#cmnt1" id="cmnt_ref1">[a]</a></sup><sup><a href="#cmnt2" id="cmnt_ref2">[b]</a></sup><sup><a href="#cmnt3"
      id="cmnt_ref3">[c]</a></sup>
  <p class="c2 c17"><span class="c0"></span></p>
  <h4 class="c33" id="h.b89880a8z05k"><span class="c39 c31 c27">Note for Django templates : only HTML-escaping</span>
  </h4>
  <p class="c2"><span class="c0">Django templates does HTML escaping but not JS escaping. (and I don&rsquo;t know about
      other kinds of escaping)</span></p>
  <p class="c2"><span>Which means placing </span><span class="c12">{{ unsafeData }}</span><span>&nbsp;in weird places in
      the HTML doc can have unexpected and risky results. Django templates allows you to place &nbsp;</span><span
      class="c12">{{ unsafeData }}</span><span>&nbsp;anywhere.</span></p>
  <p class="c2"><span class="c0">See below about safe vs unsafe places.</span></p>
  <h4 class="c33" id="h.ev0dr8582gqm"><span class="c39 c31 c27">Your dependencies can bring vulnerabilities</span></h4>
  <p class="c2"><span class="c0">Vux is a library of Vue components (cards, etc), which can be added to Vue.</span></p>
  <p class="c2"><span>It actually uses v-html (which disables escaping in Vue) so can be vulnerable to XSS attacks:
    </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://github.com/airyland/vux/search?utf8%3D%25E2%259C%2593%26q%3Dv-html%26type%3D&amp;sa=D&amp;ust=1588245407789000">https://github.com/airyland/vux/search?utf8=%E2%9C%93&amp;q=v-html&amp;type=</a></span>
  </p>
  <p class="c2"><span>Here is an example of XSS attack through Vue, done through Vux. </span><span class="c7"><a
        class="c9"
        href="https://www.google.com/url?q=https://github.com/sqreen/VueXSSDemo&amp;sa=D&amp;ust=1588245407789000">https://github.com/sqreen/VueXSSDemo</a></span>
  </p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">Lesson here : while the framework itself (Vue) does a good job, other dependencies can
      involve vulnerabilities. (that&rsquo;s true for all kinds of security problems, not just XSS).</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span>E.controle uses </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://snyk.io/&amp;sa=D&amp;ust=1588245407789000">https://snyk.io/</a></span><span
      class="c0">&nbsp;to get reports on vulnerabilities in dependencies (I don&rsquo;t know if that one would have been
      reported though).</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <ul class="c30 lst-kix_pwr720k6ndag-0 start">
    <li class="c19 c4">
      <h3 id="h.hvuwt0veukk4" style="display:inline"><span class="c20">Only inject unsafe data in safe places in the
          docs</span></h3>
    </li>
  </ul>
  <p class="c2"><span class="c0">Even within a frontend framework, it&rsquo;s a good practice to only inject
      user-provided data in safe places in your HTML doc.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">An HTML doc is complex.</span></p>
  <p class="c2"><span>Some pieces of the HTML doc are actually javascript (e.g. what&rsquo;s inside </span><span
      class="c12">&lt;script&gt;</span><span>&nbsp;tags, what&rsquo;s inside event handlers like </span><span
      class="c12">onmouseover=&rdquo;...&rdquo;</span><span class="c0">&nbsp;and other special attributes). </span></p>
  <p class="c2"><span>There is also CSS (e.g. inside </span><span class="c12">&lt;style&gt;</span><span>&nbsp;tags,
      inside style attributes like </span><span class="c14 c12">&lt;div style=&rdquo;...&rdquo;&gt;).</span></p>
  <p class="c2"><span class="c0">And parts of the docs are just HTML.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span>All 3 can be used for XSS in different ways (XSS attacking is a creative art!), and need to be
      escaped differently depending on where they are used in the HTML. (summary of how to encode properly for each kind
      of slot : from </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html%23xss-prevention-rules-summary&amp;sa=D&amp;ust=1588245407792000">OWASP
        cheatsheet on XSS, summary at the end</a></span><span class="c0">.)</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c0">If you insert user data in &ldquo;weird places&rdquo; in your HTML doc, you increase
      the risk of the escaping being done wrong, and of introducing xss. Below is a list of unsafe places (don&rsquo;t
      do that) and safe-ish places (ok with conditions).</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <h4 class="c33" id="h.q6sspy5xoevh"><span class="c31 c27 c39">Unsafe places</span></h4>
  <p class="c2"><span>Even within a framework, do not</span><span>&nbsp;build html with user-provided data in these
      places (from </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html%23rule-0---never-insert-untrusted-data-except-in-allowed-locations&amp;sa=D&amp;ust=1588245407793000">OWASP
        cheat sheet on XSS</a></span><span class="c0">&nbsp;which calls each type of place a &ldquo;slot&rdquo;):</span>
  </p>
  <p class="c2"><span
      style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 505.00px; height: 627.00px;"><img
        alt="" src="images/image1.png"
        style="width: 505.00px; height: 627.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);"
        title=""></span></p>
  <p class="c2"><span class="c0">For Django templates for example, this means you should not see : </span></p>
  <p class="c2"><span class="c14 c12">&lt;script&gt;</span></p>
  <p class="c2"><span class="c14 c12">&nbsp; {{ userProvidedData }}</span></p>
  <p class="c2"><span class="c14 c12">&lt;/script&gt;</span></p>
  <p class="c2"><span class="c0">Or </span></p>
  <p class="c2"><span class="c14 c12">&lt;!-- {{ userProvidedData }} --&gt; </span></p>
  <p class="c2"><span class="c0">Etc.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <h4 class="c33" id="h.rc7ti5mq7oyv"><span class="c39 c31 c27">Safe-ish places</span></h4>
  <p class="c2"><span class="c0">There are no fully safe places :) </span></p>
  <p class="c2"><span>But with the appropriate escaping (done by yourself or by your framework), it&rsquo;s generally ok
      to inject data in these places (rules 1 to 5 of the </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html&amp;sa=D&amp;ust=1588245407795000">OWASP
        cheatsheet</a></span><span class="c0">). </span></p>
  <p class="c2"><span class="c0">Note that you need different types of escaping for different types of places in the
      HTML, this is tricky to do right.</span></p>
  <p class="c2"><span class="c0">Note that frameworks do not always do all kinds of escaping (Django templates does not
      do JS escaping for instance, see below).</span></p>
  <p class="c2"><span class="c0">Generally, a flexible light-weight framework like Django templates allows you to do
      anything, and so is more risky (it allows you to do dangerous things). </span></p>
  <p class="c2"><span class="c0">A heavy rigid framework like Angular will force you to enter data in specific ways,
      which might be less flexible for you, but it will know better what kind of escaping to do. </span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <ul class="c30 lst-kix_liizz6qozs6c-0 start">
    <li class="c11 c4">
      <h5 id="h.x9uib4pbbbf6" style="display:inline"><span class="c3">In HTML Element Content:</span></h5>
    </li>
  </ul>
  <p class="c2"><span
      style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 431.00px; height: 229.00px;"><img
        alt="" src="images/image4.png"
        style="width: 431.00px; height: 229.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);"
        title=""></span></p>
  <p class="c2"><span class="c0">Requires HTML escaping. That&rsquo;s the basics, frameworks will usually do that
      right.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span>You may run into trouble if you have to </span><span class="c15">allow your user to input
      HTML</span><span class="c0">&nbsp;and then you want to display it on the page.</span></p>
  <p class="c2"><span class="c0">Ex : users input text with formatting to produce a blog post</span></p>
  <p class="c2"><span>Ex 2 : in e.controle users produce a formatted FAQ item, like </span><span
      class="c12">&lt;strong&gt;hello&lt;/strong&gt;</span></p>
  <p class="c2"><span class="c0">If you don&rsquo;t escape it when displaying it, you are vulnerable to XSS : not good.
    </span></p>
  <p class="c2"><span class="c0">If you do HTML-escape it, it will not be rendered as html but as text, which is the
      whole point of escaping but isn&rsquo;t what you want here. </span></p>
  <p class="c2"><span>(e.g. </span><span class="c12">&lt;strong&gt;hello&lt;/strong&gt;</span><span>, if not escaped,
      renders normally as </span><span class="c15">hello</span><span>. If escaped, it shows safely </span><span
      class="c0">&lt;strong&gt;hello&lt;/strong&gt;, but it&rsquo;s not what you want in this case).</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span>The right thing to do is to sanitize the HTML at the time of input : only allow certain tags and
      attributes, disallow &ldquo;javascript:...&rdquo; in href, etc. So that </span><span
      class="c12">&lt;strong&gt;hello&lt;/strong&gt;</span><span>&nbsp;is accepted, but </span><span
      class="c12">&lt;script&gt;breakAllTheThings()&lt;/script&gt;</span><span>&nbsp;is not.</span></p>
  <p class="c2"><span class="c0">There are libs to do this. It&rsquo;s inherently dangerous, but it can happen. Good
      luck.</span></p>
  <p class="c2"><span>You could also maybe try non-html markup (like markdown) if that works for your use case.</span>
  </p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <ul class="c30 lst-kix_2l1unvl8x131-0 start">
    <li class="c11 c4">
      <h5 id="h.8q6nkmj47wz1" style="display:inline"><span class="c3">In HTML Common Attributes, only safe ones :
        </span></h5>
    </li>
  </ul>
  <p class="c2"><span
      style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 602.00px; height: 54.67px;"><img
        alt="" src="images/image3.png"
        style="width: 602.00px; height: 54.67px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);"
        title=""></span></p>
  <p class="c2"><span>Safe HTML Attributes include:</span><span class="c8">&nbsp;</span><span
      class="c1">align</span><span class="c8">, </span><span class="c1">alink</span><span class="c8">, </span><span
      class="c1">alt</span><span class="c8">, </span><span class="c1">bgcolor</span><span class="c8">, </span><span
      class="c1">border</span><span class="c8">, </span><span class="c1">cellpadding</span><span class="c8">,
    </span><span class="c1">cellspacing</span><span class="c8">, </span><span class="c1">class</span><span class="c8">,
    </span><span class="c1">color</span><span class="c8">, </span><span class="c1">cols</span><span class="c8">,
    </span><span class="c1">colspan</span><span class="c8">, </span><span class="c1">coords</span><span class="c8">,
    </span><span class="c1">dir</span><span class="c8">, </span><span class="c1">face</span><span class="c8">,
    </span><span class="c1">height</span><span class="c8">, </span><span class="c1">hspace</span><span class="c8">,
    </span><span class="c1">ismap</span><span class="c8">, </span><span class="c1">lang</span><span class="c8">,
    </span><span class="c1">marginheight</span><span class="c8">, </span><span class="c1">marginwidth</span><span
      class="c8">, </span><span class="c1">multiple</span><span class="c8">, </span><span class="c1">nohref</span><span
      class="c8">, </span><span class="c1">noresize</span><span class="c8">, </span><span class="c1">noshade</span><span
      class="c8">, </span><span class="c1">nowrap</span><span class="c8">, </span><span class="c1">ref</span><span
      class="c8">, </span><span class="c1">rel</span><span class="c8">, </span><span class="c1">rev</span><span
      class="c8">, </span><span class="c1">rows</span><span class="c8">, </span><span class="c1">rowspan</span><span
      class="c8">, </span><span class="c1">scrolling</span><span class="c8">, </span><span class="c1">shape</span><span
      class="c8">, </span><span class="c1">span</span><span class="c8">, </span><span class="c1">summary</span><span
      class="c8">, </span><span class="c1">tabindex</span><span class="c8">, </span><span class="c1">title</span><span
      class="c8">, </span><span class="c1">usemap</span><span class="c8">, </span><span class="c1">valign</span><span
      class="c8">, </span><span class="c1">value</span><span class="c8">, </span><span class="c1">vlink</span><span
      class="c8">, </span><span class="c1">vspace</span><span class="c8">, </span><span class="c1">width</span><span
      class="c8">.</span></p>
  <p class="c2 c17"><span class="c14 c27 c15"></span></p>
  <p class="c2"><span class="c15">Always use quotes around attributes!!!</span><span class="c0">&nbsp;</span></p>
  <p class="c2"><span class="c0">Django templates is vulnerable to XSS attacks if attributes are not quoted, like this :
    </span></p>
  <p class="c2"><span class="c12">&lt;div attr={{ unsafe data causes XSS in Django here!}} &nbsp;&gt;</span></p>
  <p class="c2"><span class="c0">This is ok : </span></p>
  <p class="c2"><span class="c12">&lt;div attr=</span><span class="c12 c26">&quot;</span><span
      class="c12">{{ unsafe data is escaped properly here }}</span><span class="c12 c26">&quot;</span><span
      class="c12">&nbsp;</span><span class="c12">&nbsp;&gt;</span></p>
  <p class="c2"><span>To ensure devs don&rsquo;t forget this, you can use an HTML linter, like </span><span
      class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://github.com/htmlhint/HTMLHint/wiki/Usage%23about-rules&amp;sa=D&amp;ust=1588245407804000">HTMLHint</a></span><span>,
      either in your CI or integrated in your code editor (it has a </span><span class="c7"><a class="c9"
        href="https://www.google.com/url?q=https://marketplace.visualstudio.com/items?itemName%3Dmkaufman.HTMLHint&amp;sa=D&amp;ust=1588245407804000">plugin
        for VSCode</a></span><span>)</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <ul class="c30 lst-kix_7d95ukcf67r9-0 start">
    <li class="c11 c4">
      <h5 id="h.estbho93cx1n" style="display:inline"><span class="c3">In certain places in javascript, with
          javascript-specific escaping</span></h5>
    </li>
  </ul>
  <p class="c2"><span class="c0">This is generally tricky to escape properly, and inherently risky. </span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span>&lt;script&gt; tags contain JS, but note that some attributes actually also contain JS : event
      handlers like </span><span class="c12">onmouseover</span><span>, or </span><span
      class="c12">href</span><span>&nbsp;which can have a value like </span><span
      class="c14 c12">javascript:blablabla</span></p>
  <p class="c2 c17"><span class="c14 c12"></span></p>
  <p class="c2"><span
      style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 602.00px; height: 320.00px;"><img
        alt="" src="images/image2.png"
        style="width: 602.00px; height: 320.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);"
        title=""></span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2"><span class="c14 c15 c27">Note : Django templates only escapes HTML, and not JS.</span></p>
  <p class="c2"><span>This causes a common problem : in the example above with </span><span
      class="c12">onmouseover</span><span>, your JS will most likely be broken, since it will be full of </span><span
      class="c12 c21">&amp;#39;</span><span>&nbsp;and </span><span class="c21 c12">&amp;#34;</span><span>&nbsp;which are
      invalid in JS</span><span class="c0">. </span></p>
  <p class="c2"><span>Which means you will be tempted to disable escaping with </span><span
      class="c12">|safe</span><span class="c0">&nbsp;filter, to make your JS code work. </span></p>
  <p class="c2"><span class="c0">Which is a mistake : you are now vulnerable to XSS.</span></p>
  <p class="c2"><span class="c0">So generally, avoid injecting into JS in Django templates.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <ul class="c30 lst-kix_4q30vkomw3rj-0 start">
    <li class="c11 c4">
      <h5 id="h.gy23p28wu6mv" style="display:inline"><span class="c3">In certain places in CSS, with CSS-specific
          encoding</span></h5>
    </li>
  </ul>
  <p class="c2"><span class="c0">Again, I wouldn&rsquo;t do this with unsafe data with Django templates. But I
      don&rsquo;t really know in detail.</span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <ul class="c30 lst-kix_laxk1zsk80sx-0 start">
    <li class="c4 c11">
      <h5 id="h.hvmiojcssnwz" style="display:inline"><span class="c3">In URL query params</span></h5>
    </li>
  </ul>
  <p class="c2"><span class="c43 c12 c26">&lt;a href=</span><span
      class="c25 c12">&quot;http://www.somesite.com?test=...ESCAPE UNTRUSTED DATA BEFORE PUTTING
      HERE...&quot;</span><span class="c43 c12 c26">&gt;</span><span class="c5">link</span><span
      class="c12 c26 c43">&lt;/a &gt;</span></p>
  <p class="c2"><span>I don&rsquo;t know about Django templates here. Seems a bit crazy. Proceed with caution.</span>
  </p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <p class="c2 c17"><span class="c0"></span></p>
  <div>
    <p class="c2 c17"><span class="c0"></span></p>
  </div>
  <div class="c24">
    <p class="c45"><a href="#cmnt_ref1" id="cmnt1">[a]</a><span class="c0">Est-ce bien utile montrer comment nous avons
        nettoyer le linge salle ?</span></p>
    <p class="c45"><span class="c0">Je ne suis pas s&ucirc;r de ce que &ccedil;a apporte de pointer sur la
        r&eacute;solution sp&eacute;cifique de e.contr&ocirc;le. Mais je aussi, peut-&ecirc;tre qu&#39;il n&#39;y rien
        de mal &agrave; montrer.</span></p>
  </div>
  <div class="c24">
    <p class="c45"><a href="#cmnt_ref2" id="cmnt2">[b]</a><span class="c0">En fait, ca me parait pas facile a
        comprendre, et potentiellement un probleme courant avec Vue. Apres tout, une des raisons du choix de Vue,
        c&#39;est qu&#39;on pouvait en mettre des petits bouts dans des Django templates. Donc c&#39;est un cas qui
        m&#39;a l&#39;air courant, et que j&#39;ai trouv&eacute; pas facile &agrave; r&eacute;soudre (j&#39;ai
        ram&eacute; pas mal pour decider quoi faire)</span></p>
  </div>
  <div class="c24">
    <p class="c45"><a href="#cmnt_ref3" id="cmnt3">[c]</a><span class="c0">J&#39;essaie d&#39;expliquer mieux pourquoi
        c&#39;est un cas courant.</span></p>
  </div>