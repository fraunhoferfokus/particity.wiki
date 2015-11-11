## Developers
### Configuring Liferay
 Q: How do I enable logging in Liferay?  
 A: Create the file LIFERAY_HOME/TOMCAT_HOME/webapps/ROOT/WEB-INF/META-INF/portal-log4j-ext.xml and insert

    <?xml version="1.0"?>
    <!DOCTYPE log4j:configuration SYSTEM "log4j.dtd">
    <log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/">
        
        <category name="de.fraunhofer">
                <priority value="ALL" />
        </category>

        <category name="de.particity">
                <priority value="ALL" />
        </category>
        
        <category name="org.apache.jsp.pages">
                <priority value="ALL" />
        </category>
    </log4j:configuration>
Additionally, place a log4j DTD (log4j.dtd) in the same directory. You can get it from [here](https://opensource.apple.com/source/CPANInternal/CPANInternal-62/Log-Log4perl/xml/log4j-1.2.dtd?txt)
___
 Q: How do I disable caching (e.g. themes, JS and CSS) in Liferay?  
 A: Edit LIFERAY_HOME/TOMCAT_HOME/webapps/ROOT/WEB-INF/classes/portal-ext.properties and insert

    theme.css.fast.load=false
    theme.images.fast.load=false
    javascript.fast.load=true
    javascript.log.enabled=false
    layout.template.cache.enabled=false
    velocity.engine.resource.manager.cache.enabled=false
    com.liferay.portal.servlet.filters.cache.CacheFilter=false
    com.liferay.portal.servlet.filters.themepreview.ThemePreviewFilter=true
    com.liferay.portal.servlet.filters.minifier.MinifierFilter=false
    com.liferay.filters.strip.StripFilter=false
    browser.launcher.url=
    combo.check.timestamp=true
    freemarker.engine.cache.storage=soft:1
    freemarker.engine.modification.check.interval=0
    openoffice.cache.enabled=false
___