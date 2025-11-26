<template>
  <section class="page-section">
    <b-container>
      <HeaderPage title="Especialistas" />

      <!-- Portfolio Grid Items -->

      <b-row>
        <b-col cols="2"></b-col>
        <b-col>
          <table class="table table-striped">
            <thead class="thead-dark">
              <tr>
                <th scope="col">
                  NOME
                </th>
                <!--<th scope="col">NOME</th>-->
                <th scope="col">GRUPO FOCO</th>
                <th scope="col" class="d-none d-md-table-cell">
                  DATA INICIO
                </th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="specialist of specialists"
                @click="isMobile ? goToDetails(specialist._id) : null"
                :key="specialist._id"
                class="clickable-row"
              >
                <td class="pt-4">{{ specialist.name }}</td>
                <td class="pt-4">{{ specialist.focusGroup }}</td>
                <td class="pt-4 d-none d-md-table-cell">
                  {{ specialist.startedAt }}
                </td>
              </tr>
            </tbody>
          </table>
        </b-col>
        <b-col cols="2"></b-col>
      </b-row>
    </b-container>
  </section>
</template>

<script>

import HeaderPage from "@/components/HeaderPage.vue";
import { FETCH_SPECIALISTS } from "@/store/specialists/specialist.constants";

import { mapGetters } from "vuex";

export default {
  name: "listSpecialists",
  components: {
    HeaderPage
  },
  data: function() {
    return {
      specialists: []
    };
  },
  computed: {
    ...mapGetters("auth", ["getProfile"]),
    ...mapGetters("specialist", ["getSpecialists", "getMessage"]),
    classSorter() {
      return {
        "fas fa-sort-alpha-up": !this.reverse,
        "fas fa-sort-alpha-down": this.reverse
      };
    }
  },
  methods: {
    fetchSpecialists() {
      this.$store.dispatch(`specialist/${FETCH_SPECIALISTS}`).then(
        () => {
          this.specialists = this.getSpecialists;
        },
        err => {
          this.$alert(`${err.message}`, "Erro", "error");
        }
      );
    }
  },
  created() {
    this.fetchSpecialists();
  }
};
</script>
