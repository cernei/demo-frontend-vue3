<script setup>

import http from "@libs/http.js";
import {reactive} from "vue";

const props = defineProps(['form', 'layout'])

function getError(fieldName) {
  return (props.form.submitted || props.form.errors[fieldName]) ? props.form.errors[fieldName] : ''
}
const fieldNames = Object.keys(props.form.config);
const dictionaries = reactive({});

fieldNames.forEach(fieldName => {
  const field = props.form.config[fieldName];
  if (field.dictionary) {
    http.post('/dictionaries/' + field.dictionary).then((axiosResponse) => {
      dictionaries[fieldName] = axiosResponse.data.data;
    })
  } else if(field.options) {
    dictionaries[fieldName] = field.options;
  }
})

function onSelect(fieldName, obj) {
  props.form.state[fieldName] = obj.value.value;
}
</script>

<template>
  <div class="p-component flex gap-3 flex-column">
    <div class="flex gap-3" v-for="row in layout">
      <div class="flex-1" v-for="fieldName in row" >
        <label :for="fieldName" class="block text-900 font-medium mb-2">
          {{ form.config[fieldName].label  }}
        </label>
        <template v-if="form.config[fieldName].component === 'text'">
          <InputText :id="fieldName"
                     type="text"
                     class="w-full"
                     :class="{ 'p-invalid': form.errors[fieldName] }"
                     v-model="form.state[fieldName]"
                     :disabled="form.config[fieldName].disabled"
                     @input="form.validate(fieldName)"
          />

          <small class="p-error ml-1">{{ getError(fieldName) }}</small>
        </template>
        <template v-if="form.config[fieldName].component === 'password'">
          <InputText :id="fieldName"
                     type="password"
                     class="w-full"
                     :class="{ 'p-invalid': form.errors[fieldName] }"
                     v-model="form.state[fieldName]"
                     :disabled="form.config[fieldName].disabled"
                     @input="form.validate(fieldName)"
          />

          <small class="p-error ml-1">{{ getError(fieldName) }}</small>
        </template>
        <template v-if="form.config[fieldName].component === 'list'" >
          <table>
            <tbody>
            <tr>
              <td v-for="fieldName in form.config[fieldName].form.layout[0]" >
                {{ fieldName }}
              </td>
            </tr>
            <tr v-for="listRow in form.state[fieldName]">
              <td class="" v-for="listFieldName in form.config[fieldName].form.layout[0]" >
                <InputText :id="fieldName"
                           type="text"
                           class="w-full"
                           :value="listRow[listFieldName]"
                           :disabled="true"
                           @input="form.validate(fieldName)"
                />
              </td>
            </tr>
            </tbody>
          </table>
        </template>
        <template v-if="form.config[fieldName].component === 'textarea'">
          <Textarea class="w-full"
                    :class="{ 'p-invalid': form.errors[fieldName] }"
                    v-model="form.state[fieldName]"
                    @input="form.validate(fieldName)"
                    rows="5" cols="30"
          />
          <small class="p-error ml-1">{{ getError(fieldName) }}</small>
        </template>
        <template v-if="form.config[fieldName].component === 'select'">
          <Dropdown v-model="form.state[fieldName]"
                    :class="{ 'p-invalid': form.errors[fieldName] }"
                    @change="form.validate(fieldName)"
                    :options="dictionaries[fieldName]"
                    optionLabel="name"
                    placeholder="Select a value"
                    optionValue="id"
                    class="w-full" />
          <!--                    @change="(obj) => onSelect(fieldName, obj)"-->

          <small class="p-error ml-1">{{ getError(fieldName) }}</small>
        </template>
        <template v-if="form.config[fieldName].component === 'checkbox-group'">
          <div class="grid ml-3">
            <div
              v-for="option in dictionaries[fieldName]"
              :key="option.id"
              class="col-3 flex align-items-center gap-1"
            >
              <Checkbox
                v-model="form.state[fieldName]"
                :inputId="option.id"
                :name="fieldName"
                :value="option.id"
              />
              <label :for="option.id" class="text-800 text-sm ml-1">
                {{ option.name }}
              </label>
            </div>
          </div>
          <small class="p-error ml-1">{{ getError(fieldName) }}</small>
        </template>

      </div>
    </div>
  </div>

</template>

<style scoped>

</style>