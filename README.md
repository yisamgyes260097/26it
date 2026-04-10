import streamlit as st

st.title('나의 첫 웹 서비스 만들기!!')
name = st.text_input('전혜진 : ')
menu = st.selectbox('좋아하는 음식을 선택해주세요:', ['망고빙수','아몬드봉봉'])

if st.button('인사말 생성') : 
  st.write(f'{name}님! 당신이 좋아하는 음식은 {menu}군요?! 저도 좋아요!!')
