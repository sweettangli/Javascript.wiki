//1.封装一个给数组去重排序的方法,调用方法把运行的结果alert出来必须与题干要求的命名和数组完全相同。

            function supersort(arr){
			 return	Array.from(new Set(arr)).sort(function(a,b){
					return a-b;
				})
	     }
	     var arr=[3,2,7,2,8];
	     console.log(supersort(arr));//[2,3,7,8];



//2.写一个方法toArray，可以把对象{0:1,1:2,length:2}转换为数组并返回（不能用循环，不能自己创建数组）


			function toArray(obj){
				return Array.from(obj);
			}
			var obj={0:1,1:2,length:2};
			console.log(toArray(obj));//Array(2)



//3.利用代码分别写出es6和es5 子类继承父类的方法。




//4.写一个方法实现在不使用临时变量的情况下交换两个数字
        方法一：


		function changenum(a,b){
				a=b-a;
				b=b-a;
				a=a+b;
				console.log(a,b);
		}
		changenum(2,5);//5,2



        方法二：              
		function changenum(a,b){
				a=a^b;
				b=a^b;
				a=a^b;
			 console.log(a,b);
		}
		changenum(2,7);//7,2


 
         方法三：
                var a=5;
                var b=8;
                function changenum(num1,num2){
                    return [num1,num2];
                }
                [b,a]=changenum(5,8);
                console.log(a,b);
         


//5.写一个方法实现反转每个单词中字符的顺序。
       方法一：


            function reverse(str){
		     var arr=str.split(' ');
		      for(var i=0;i,arr.length;i++){
			    arr[i]=arr[i].split("").reverse().join('');
	               }
		    return arr.join('');
            }
           var str='you must have taken the best exam';
           console.log(reverse(str));//uoy tsum evah nekat eht tseb maxe

       方法二：


            function reverse(str){
                   return str.split(' ').reverse().join(' ').split('').reverse().join('');
             }
              

           
//6.完成一个函数，接受数组作为参数，数组元素为整数或者数组，数组元素包含整数或数组，函数返回扁平化后的数组，如：[1,[2,[[3,4],5],6]] = > [1,2,3,4,5,6]。


      var newArr=[];
      function arra(arr){
	 for(var i=0;i<arr.length;i++){
		if(Array.isArray(arr[i])){
                    //newArr=newArr.concat(arra(arr[i]));
                      arra(arr[i]);
		}else{
		      newArr.push(arr[i]);
		}
	}
	return newArr;
      }
     var arr=[1,[2,[[3,4],5],6]];
     console.log(arra(arr));//[1,2,3,4,5,6]


//7.给数组对象增加一个方法，要求求出两个数组的交集，注意，交是集中的元素应该唯一的


    function jiaoji(arr1,arr2){
	var arr3=[];
	for(var i=0;i<arr1.length;i++){
		if(arr2.indexOf(arr1[i])!=-1){
			arr3.push(arr1[i]);
		}
	}
	 console.log(arr3);
     }
	var arr1=[2,5,8,6,1];
	var arr2=[3,5,8,0];
	jiaoji(arr1,arr2);//[5,8]


//8.写一个方法deepCopy实现拷贝数组后，修改新数组


   	var deepCopy = function(obj) {
	           if (typeof obj !== 'object') return;
	           var newObj = obj instanceof Array ? [] : {};
			  for (var key in obj) {
			        if (obj.hasOwnProperty(key)) {
			            newObj[key] = typeof obj[key] === 'object' ? deepCopy(obj[key]) : obj[key];
			        }
	                   }
	  return newObj;	
         }	    
     



			
		
			