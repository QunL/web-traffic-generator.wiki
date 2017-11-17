Fast surf/navigate web page with URL retrieving by python
liqun@ncl.sg 2017-11-15

It is very easy of using python urllib2 module to get a web page. The whole code looks like:
            self.url_opener = urllib2.build_opener()
        try:
            req = self.url_opener.open(url, timeout=self.url_timeout)
            page_content = req.read()
            status = req.getcode()
            page_size = len(page_content)
        except urllib2.HTTPError, exp:
            logging.getLogger(self.log_entity).error('HTTPError[%s] to [%s]',
                str(exp.code) + str(exp.reason), url)
            return ''
        except urllib2.URLError, exp:
            logging.getLogger(self.log_entity).error(
                'HTTPURLError [%s] to [%s]', str(exp.reason), url)
            return ''
        except Exception:
            import traceback
            logging.getLogger(self.log_entity).error('Exception: ' + traceback.format_exc())
            return ''
You can use other modules to implement, such as request.
If we want surf/navigate the web page, we need retrieving URL from the web page. Normally there are two ways to retrieve URLS. One way is using RE(regular express).
        links1 = set()
        pattern=r"(?:href\=\")(https?:\/\/[^\"]+)(?:\")"
        matches = re.findall(pattern, str(page_content))
        for match in matches: 
            links1.add(match)
The other way is using BeautifulSoup to analysis the whole page and retrieve URLS. 
    from BeautifulSoup import BeautifulSoup
    #, SoupStrainer
    links2 = set()
    for link in BeautifulSoup(page_content).findAll('a', href=True):
        #, parseOnlyThese=SoupStrainer('a')):
        links2.add(link.get('href'))
We compare the methods. RE is faster but gets less URLs than BS. 
Improve our regular expression
RE depends on the regular express we provide. There are some URLS which can not be retrieved by the above expression.
RE can not get the following URL. We improve our re step by step. 
<a href="//xxx.xxx.com">xxxxx</a><b>
<a href="/yyy/yyy">yyy</a><b>
URL1://geo.craigslist.org/iso/hk
URL1:/d/resumes/search/rrr
        pattern = r"(?:href\=\")(https?:\/\/[^\"]+|(?:\/?\/)[^\"]+(?:\")"

<a href="?lang=af&amp;setlang=1">afrikaans</a><b>
    pattern=r"(?:href\=\"|\&quot\;)(https?:?\/\/[^\"]+|(?:\/?\/)[^\"]+|(?:\?)[^\"]+)(?:\")"

After that we find we get more URLs than BS on some pages. It is because some web sites use javascript code to produce URLs which BS can not retrieve. 

But there are some pages RE still can not get all URLs as same as BS for Javascript reson. Suchas youtube.com, there have url like the following. We need another regular expression to retrieve URLs.

"webNavigationEndpointData":{"url":"/watch?v=Z_fNOPwGI7k","webPageType":"WATCH"}},"shortBylineText"

Remedy the incomplete URLs
Some URLs can not be used directly, such as 
"?lang=af&amp;setlang=1" "//xxx.xxx.com" "/yyy/yyy"
We need remedy these URLs before we use it.

Compare URLs and performance between RE and BS

Re use time: 0:00:00.006000
############################################
BQ use time: 0:00:01.406000
#############
Only1:http://trip.elong.com/
Only1:http://wlaqz.cac.gov.cn/
Only1://mat1.gtimg.com/www/icon/favicon2.ico
Only1:http://xw.qq.com/index.htm
Only1:http://www.beijing-2022.cn/
Only1://mat1.gtimg.com/www/qq_index/css/qq_1614f7ea.css
Only1://mat1.gtimg.com/www/css/qq2012/hot_word_sogou.css
Only1:http://yue.qq.com/
Only1:http://www.qq.com/pad/
Only1:http://news.qq.com/world_index.shtml
Only1:http://xw.qq.com/simple/s/index/
Only1:http://v.qq.com/mobile/index.html
Got URL NUM 727:715 Only:12:0
Done.

You can use my surfweb.py to surf/navigate the web page. The above codes are from surfweb.py.  https://github.com/QunL/web-traffic-generator/blob/master/surfweb.py 


