1. 绑定的数据对象不必内联在模板里：
<div v-bind:class="classObject"></div>
data:{
  classObject: {
    active: true,
    'text-danger': false,
  },
},

2. 计算属性，动态的根据实例数据，返回class
<div v-bind:class="classObject"></div>
computed: {
  classObject: function() {
    return {
      active: this.isActive,
      'text-danger': this.isDanger,
    };
  },
},