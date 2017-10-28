<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title></title>
		<style type="text/css">
			#box{
				width:80px;
				height: 80px;
				background: red;
				border-radius: 50%;
				position: absolute;
				left: 0px;
				top: 0px;
			}
		</style>
	</head>
	<body>
		<div id="box">
			
		</div>
		<script type="text/javascript">
			//模拟边界运动+重力加速度运动
			var oDiv=document.getElementById('box');
			var speedx=2;
			var speedy=2;
			var timer=setInterval(function(){
				//每隔8毫秒就会重新获取offsetLeft值，每秒位移相等所以匀速
				//这里的speedx和speedy相当于单位时间内的位移量
				speedy++;//竖直方向每单位时间内位移量增加---加速度
				var x=oDiv.offsetLeft+speedx;
				var y=oDiv.offsetTop+speedy;
				if(x>=document.documentElement.clientWidth-oDiv.offsetWidth){
					x=document.documentElement.clientWidth-oDiv.offsetWidth
					speedx*=-1;//当碰撞到边界的时候位移量变成负数--速度方向相反
					
				}else if(x<0){
					x=0;
					speedx*=-1;
					
				}
				if(y>=document.documentElement.clientHeight-oDiv.offsetHeight){
					y=document.documentElement.clientHeight-oDiv.offsetHeight
					speedy*=-0.9;//每次碰撞过后都会有速度的损耗--摩擦力
					speedx*=0.9;//垂直速度损耗水平方向也会损耗
				}else if(y<0){ 
					y=0;
					speedy*=-1;
					
				}
				oDiv.style.left=x+"px";
				oDiv.style.top=y+"px";
				document.title=speedy;
				
				//小球停下来的条件，最小单位为1px；
				if(Math.abs(speedx)<1){
					speedx=0;
				}
				if(Math.abs(speedy)<1){
					speedy=0;
				}
				
				//小球停下来就要清除定时器，一般开启定时器都要清除定时器
				if(speedx==0&&speedy==0&&y==document.documentElement.clientHeight-oDiv.offsetHeight){
					clearInterval(timer);
				}
				},20)
		</script>
	</body>
</html>
