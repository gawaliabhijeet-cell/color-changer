# project related to Dom






# solution code

## project 1
``` javascript
    const buttons = document.querySelectorAll('.button');
const body = document.querySelector('body');

buttons.forEach(function (button) {
  console.log(button);
  button.addEventListener('click', function (e) {
    console.log(e);
    console.log(e.target);
    if (e.target.id === 'grey') {
      body.style.backgroundColor = e.target.id;
    } else if (e.target.id === 'white') {
      body.style.backgroundColor = e.target.id;
    } else if (e.target.id === 'blue') {
      body.style.backgroundColor = e.target.id;
    } else if(e.targer.id === 'yellow') {
      body.style.backgroundColor = e.target.id;
    }else {
      body.style.backgroundColor = 'purple';
    }
  });
});

```

# Output

[ckick here](output.png)
