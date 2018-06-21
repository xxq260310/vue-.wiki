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

3.vue组件
Vue.component('button-danger', {
  data: function() {
    return {
     count: 0,
    };
  },
  template: <div v-on:click="count++">you clicked me {{ count }} times</div>
});
vue的组件的data不是一个原始对象，必须是一个函数，因为需要做到组件复用时，互相是不影响的实例。
向组件传值，用props，
Vue.component('prop-component', {
  data: function() {
    return {
     a: 1,
    };
  },
  props: ['title'],
  template: <div>{{ title }}</div>,
});

<prop-component title="qqqqqqq"></prop-component>

给props静态传值和动态传值
props: {
  title: String,
  likes: Number,
  isPublished: Boolean,
  commentIds: Array,
  author: Object,
  name: String,
}

<prop-component title="qqqqqqq" v-bind:name="name"></prop-component>

传入一个布尔值：
<!-- 包含该 prop 没有值的情况在内，都意味着 `true`。-->
<blog-post is-published></blog-post>

<!-- 即便 `false` 是静态的，我们仍然需要 `v-bind` 来告诉 Vue -->
<!-- 这是一个 JavaScript 表达式而不是一个字符串。-->
<blog-post v-bind:is-published="false"></blog-post>

<!-- 用一个变量进行动态赋值。-->
<blog-post v-bind:is-published="post.isPublished"></blog-post>

传入一个数字：
<!-- 即便 `42` 是静态的，我们仍然需要 `v-bind` 来告诉 Vue -->
<!-- 这是一个 JavaScript 表达式而不是一个字符串。-->
<blog-post v-bind:likes="42"></blog-post>

<!-- 用一个变量进行动态赋值。-->
<blog-post v-bind:likes="post.likes"></blog-post>

<!-- 即便数组是静态的，我们仍然需要 `v-bind` 来告诉 Vue -->
<!-- 这是一个 JavaScript 表达式而不是一个字符串。-->
<blog-post v-bind:comment-ids="[234, 266, 273]"></blog-post>

<!-- 用一个变量进行动态赋值。-->
<blog-post v-bind:comment-ids="post.commentIds"></blog-post>

<!-- 即便对象是静态的，我们仍然需要 `v-bind` 来告诉 Vue -->
<!-- 这是一个 JavaScript 表达式而不是一个字符串。-->
<blog-post v-bind:author="{ name: 'Veronica', company: 'Veridian Dynamics' }"></blog-post>

<!-- 用一个变量进行动态赋值。-->
<blog-post v-bind:author="post.author"></blog-post>

传入一个对象的所有属性
如果你想要将一个对象的所有属性都作为 prop 传入，你可以使用不带参数的 v-bind (取代 v-bind:prop-name)。例如，对于一个给定的对象 post：

post: {
  id: 1,
  title: 'My Journey with Vue'
}
下面的模板：

<blog-post v-bind="post"></blog-post>
等价于：

<blog-post
  v-bind:id="post.id"
  v-bind:title="post.title"
></blog-post>

4. Prop验证
Vue.component('my-component', {
  props: {
    // 基础的类型检查 (`null` 匹配任何类型)
    propA: Number,
    // 多个可能的类型
    propB: [String, Number],
    // 必填的字符串
    propC: {
      type: String,
      required: true
    },
    // 带有默认值的数字
    propD: {
      type: Number,
      default: 100
    },
    // 带有默认值的对象
    propE: {
      type: Object,
      // 对象或数组且一定会从一个工厂函数返回默认值
      default: function () {
        return { message: 'hello' }
      }
    },
    // 自定义验证函数
    propF: {
      validator: function (value) {
        // 这个值必须匹配下列字符串中的一个
        return ['success', 'warning', 'danger'].indexOf(value) !== -1
      }
    }
  }
})

5. prop验证，
可以自定义验证，vue会通过instance of来检测，prop是否属于这个实例

额外的，type 还可以是一个自定义的构造函数，并且通过 instanceof 来进行检查确认。例如，给定下列现成的构造函数：

function Person (firstName, lastName) {
  this.firstName = firstName
  this.lastName = lastName
}
你可以使用：

Vue.component('blog-post', {
  props: {
    author: Person
  }
})

6.v-model的使用
v-model默认利用名为value的prop和input事件
但是像，单选框、复选框这些东西，可以利用model自定义需要的prop。

Vue.component('base-checkbox', {
 model: {
  prop: 'checked',
  event: 'change',
 },
 props: {
  checked: Boolean,
 },
 template: 
  <input
   type="checkbox"
   v-bind:checked="checked"
   v-on:change="$emit('change', $event.target.checked)"
  />
});

现在可以使用了，<base-checkbox v-model="lovingVue"></base-checkbox>
