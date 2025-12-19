<script setup lang="ts">
  import { ref , computed, onMounted} from 'vue';
  import type { Ref  } from 'vue';
import ListItem from './ListItem.vue';

type Item = {
title: string;
checked: boolean;
}
const storedItems: Ref<Item[]> = ref([])
const newTask :Ref<Item[]> = ref([])
const InitialLists=():void=>{
  if(storedItems.value.length===0){
    const listItemsForLocalStorage=[
{ title: 'Learn Vue 3', checked: false },
{ title: 'Learn TypeScript', checked: true },
{ title: 'Build a Todo App', checked: false },
{title: 'Test Todos' ,checked:true}

    ]
    setToLocalStorage(listItemsForLocalStorage)
    storedItems.value=listItemsForLocalStorage
  }
}

// const listItems:Ref<Item[]> = ref([
// { title: 'Learn Vue 3', checked: false },
// { title: 'Learn TypeScript', checked: true },
// { title: 'Build a Todo App', checked: false },
// {title: 'Test Todod' ,checked:true}

// ]);
onMounted(()=>{
  InitialLists()
  storedItems.value = getFromLocalStorage()
})

const updateItem=(item:Item): void=>{
  const updateItem = findItemInList(item)
  if(updateItem){
  toggleItemChecked(updateItem)
  setToLocalStorage(storedItems.value)
  }
}

  const findItemInList =(item:Item):Item|undefined=>{
    return storedItems.value.find((itemInList: Item)=> itemInList.title === item.title)
  }
const toggleItemChecked=(item:Item):void=>{
  item.checked=!item.checked
}
// sort The
const sotedList = computed(()=>[...storedItems.value].sort((a,b)=>(a.checked?1:0)-(b.checked?1:0)))

const setToLocalStorage= (item:Item[]):void=>{
  localStorage.setItem('list-items',JSON.stringify(item))

}

const getFromLocalStorage= ():Item|[]=>{
  const stored=localStorage.getItem('list-items')
  if(stored){
    return JSON.parse(stored)
  }
  return[]
}
</script>

<template>
    <ul>
        <li
            v-for="Item in sotedList"
            :key="Item.title">
 <ListItem :is-checked="Item.checked " @click.prevent="updateItem(Item)">{{ Item.title }}</ListItem>
        </li>

    </ul>
</template>
<style scoped>
label {
cursor: pointer;
}
.checked {
text-decoration: line-through;
}
</style>
