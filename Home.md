 <button onclick="getInfo();">获取信息</button>
    
    <script>
        function getInfo() {
            //获取当前网址，如： http://localhost:8081/index
            var curWwwPath = window.document.location.href;
            //获取主机地址之后的目录，如： idnex
            var pathName = window.document.location.pathname;
            var pos = curWwwPath.indexOf(pathName);
            //获取主机地址，如： http://localhost:8081
            var localhostPaht = curWwwPath.substring(0, pos);
            alert(curWwwPath);
        }
    </script>
