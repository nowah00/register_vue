<script>
export default {
  data() {
    return {
      name: '',
      email: '',
      password: '',
      passwordConfirm: '',
      notMatchMsg: '',
      register: false,

      ErrorMsg: {
        nameError: '이름은 두 글자 이상 입력해야 합니다.',
        emailError: '올바른 이메일 형식이 아닙니다.',
        passwordError: '비밀번호는 8글자 이상이어야 합니다.',
        passwordConfirmError: '비밀번호가 일치하지 않습니다.',
      },

      Msg: {
        nameMsg: '',
        emailMsg: '',
        passwordMsg: '',
      },
    };
  },

  computed: {
    isNameValid() {
      if (this.name.length < 2) {
        this.nameMsg = this.ErrorMsg.nameError;
      }
      return (this.nameMsg = '');
    },

    isEmailValid() {
      if (!this.email.includes('@')) {
        this.emailMsg = this.ErrorMsg.emailError;
      }
      return (this.emailMsg = '');
    },

    isPasswordValid() {
      if (this.password.length < 8) {
        this.emailMsg = this.ErrorMsg.passwordError;
      }
      return (this.passwordMsg = '');
    },

    isEmailValid() {
      if (!this.email.includes('@')) {
        this.emailMsg = this.ErrorMsg.emailError;
      }
    },

    isValid() {
      this.isNameValid === '',
        this.isEmailValid === '',
        this.isPasswordValid === '';
      return (register = true);
    },

    submitted() {
      alert(
        '이름 : ' +
          this.username +
          '\n이메일 : ' +
          this.email +
          '\n비밀번호 : ' +
          this.password +
          '\n비밀번호 확인 : ' +
          this.confirm_password
      );
    },
  },
};
</script>

<template>
  <form>
    <label>이름: </label>
    <input type="text" id="name" name="name" v-model="name" />
    <span>{{ nameMsg }}</span>
    <br />
    <br />

    <label>이메일: </label>
    <input type="text" id="email" name="email" v-model="email" />
    <span>{{ emailMsg }}</span>
    <br />
    <br />

    <label>비밀번호: </label>
    <input type="text" id="password" name="password" v-model="password" />
    <span>{{ passwordMsg }}</span>
    <br />
    <br />

    <label>비밀번호 확인: </label>
    <input
      type="text"
      id="passwordConfirm"
      name="password"
      v-model="passwordConfirm"
    />
    <span>{{ notMatchMsg }}</span>
    <br />
    <br />

    <input
      type="submit"
      value="회원가입"
      :disabled="!register"
      @click="submitted"
    />
  </form>
</template>

<script></script>
