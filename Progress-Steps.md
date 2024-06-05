# Learnings:
> emitt <br/>
>> use `#idName` to add an id to a div, ex `.progress#progress` == `<div class="progress" id="progress"></div>` <br/>
# CSS:

> Progress Contianer <br/>
![image](https://github.com/njahn88/Web-Development/assets/101282640/21882f30-6c2f-4214-ba80-6161660f1957)
>> `position: relative`: allows for child objects to be `position: absolute` <br/>
>> `max-width: 100%` it will take up 100% of the available with which in this case is `width: 350px`<br/>

> Progress <br/>
![image](https://github.com/njahn88/Web-Development/assets/101282640/fb0488db-1611-4804-ba94-a28510c9e505)
>> `position: absolute` allows for the position to not be effected by flex <br/>
>> `top: 50%` how far below the top margin it will sit, 25% would be closer to the top <br/>
>> `z-index: -1` allows it to sit behind the other content <br/>
>> `width: 50%` controls how long the bar is, 0 is no bar - 100 is full <br/>

> Grey Bar <br/>
![image](https://github.com/njahn88/Web-Development/assets/101282640/7755e14b-9ea8-4f52-b12a-189aaf72b5db)
>> `::before` will insert content before <br/>
>> `width: 100%` since the width wont change we set it to the max with of the container <br/>

> Progress Circles <br/>
![image](https://github.com/njahn88/Web-Development/assets/101282640/4f986d19-1945-4913-b7fe-8a8ec062b536)
>> `background-color: white` changes the background color <br/>
>> `color: #999` content inside the circle ie the numbers will have this color <br/>
>> `border-radius: 50%` will allow for rounded edges <br/>
>> `display: flex` will allow for the inside content to be flexed <br/>
>> `align-items: center, justify-content: center` will put the numbers in the middle of the circle <br/>

> CSS variables <br/>
![image](https://github.com/njahn88/Web-Development/assets/101282640/dc5afd4f-fa2e-4aef-b035-c19cd4cfbe6d)
>> allows for use of variables in other parts of the code

> Button <br/>
![image](https://github.com/njahn88/Web-Development/assets/101282640/b826235a-45ea-4247-a61b-b33e2b63d424)
>> `btn:active` when clicked do inside <br/>
>> `btn:focus` when focused ie only thing clicked <br/>
>> `btn.disabled` with the disabled boolen do inside <br/>

# Javascript:
![image](https://github.com/njahn88/Web-Development/assets/101282640/6ea060aa-cfe3-4e96-ad1a-0cbabaeba4c3)
>> `circles.forEach((circle, idx)` allows us to get each circle and its index <br/>
>> `progress.style.width` allows us to change the style of the CSS <br/>
>> `prev.disabled` allows us to specify if the button is disabled <br/>






